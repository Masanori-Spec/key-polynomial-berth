# KeyPolynomialBerth 1.0

[配布ZIPをダウンロード](./KeyPolynomialBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**既存GLBの移動アニメーションを、全期間の軌道を厳密に保持しながら最少の既存キー列に圧縮するオフラインツール。**

ゲーム小物の移動アニメーションには、同一直線・同じ保持区間、または一つの三次多項式を細分化しただけのキーが含まれる場合があります。単に端点が一致しても中間の曲線は同じとは限りません。本ツールは保存されたfloat32を厳密有理数として読み、STEP・LINEAR・CUBICSPLINEの区分多項式を比較。始終キーと明示保護キーを維持した最短キー列を求めます。コピーオンライトで未選択サンプラー/メッシュを保護し、BINとGLBの両方が縮小する場合だけ候補とします。

比較レビュー（配布ZIP内: review.html） で、モデル曲線、キー削減、実アプリ誤差を見られます。

## すぐ試す

- mixed-shared：4選択サンプラー＋1未選択。合計55キー減、BIN 1,336→560 B、GLB 3,316→3,044 B。共有の時刻/値アクセサを未選択用に保持し、同じ新時刻列を再利用。STEP、LINEAR、定数CUBICの実Blender/Godot評価が一致。
- piecewise-protected：折点と指定キーを残して17→5キー。
- cubic-godot：真正の三次スプライン x=t², y=t³/8。17→2キー、Godotの元候補差9.54e-7 units、理想値との差2.575e-5 units。**Godot専用の検証結果です。Blender 4.3.2の通常インポートでは元候補差4.74029、理想値差4.73987 unitsという大きな実測不一致があるのでBlender用には使用しないでください。**
- cubic-both-hold：同じ厳密曲線でも両エンジン必須だと保留。copy-on-write-no-saving：キー数は減るが全体サイズが増えるのでHOLD。非冗長キー/全キー保護もHOLD。

## 実行

Python 3.10以上（コアは標準ライブラリ）、ローカルのBlender/Godot CLI。検証環境はBlender 4.3.2、Godot 4.8 stable。外部通信、アカウント、有料APIなし。

    python3 key_polynomial.py inspect examples/mixed-shared/source.glb
    python3 key_polynomial.py compact examples/mixed-shared/source.glb examples/mixed-shared/plan.json my-result

inspectのplan_templateを使用し、原本SHA-256とサンプラー番号を確認してから指定します。plan.jsonの形:

    {"source_sha256":"inspectで得たSHA-256",
     "samplers":[0,1,3,4],"protect":{"1":[6],"3":[6]},"consumer":"both"}

サンプラー番号と保護キー番号は0始まり。始点・終点は常に保護。protectのキーはサンプラー番号の文字列、値は元の既存キー番号。指定されていないサンプラーはそのまま。consumerはboth（両方必須）、godot、blender。単独消費者を指定する場合も両方を試測し、もう一方の不一致を明記します。既定の両対応を弱めるための明示選択です。出力先は未作成フォルダ。PASS（終了0）のみcandidate.glbとreport.json、HOLD（終了3）は報告のみ、既存出力拒否は終了2。元GLBは変更しません。

## 厳密モデル

float32時刻・値・接線を丸めない有理数として読み出し、隣接キー区間の3成分を絶対時刻tの次数3以下の多項式に展開します。STEPは左値の定数、LINEARは一次、CUBICSPLINEはglTFのHermite基底（接線は秒当り、区間長で乗算）。STEPの半開区間とキー時刻の値を別に考慮し、末尾キーは保持します。

キーiからjへ辺を張ってよい条件：(1) 保護キーを飛び越えない、(2) i,jの元値/接線で直接作る候補区間多項式が、元i〜j内のすべての区間多項式と同一。厳密係数比較なので評価点の間も同値。DAG最短路で保持キー数を最小化、同数は辞書順。最小性は**元のキー値/接線・時刻・補間方式を変えず、キー削除のみ可能**な範囲であり、新規キーや補間方式変更を含む全表現・ファイルサイズの世界最適ではありません。残した全float32記録は元のバイト。数値の+0/-0は同じ有理値として扱います。

選択サンプラーのみの不要になったアクセサを整理してBIN再構成。他の参照に生きている元アクセサ・未選択サンプラー・未使用でも変更対象でないアクセサは維持し、同一の新規時刻列/値列はバイトとアクセサ情報が完全一致する場合に再利用。全ての保持アクセサとメッシュのバイトを再解析で照合します。再構成後も各新多項式と元の全区間を再比較。GLBおよびBINの両サイズが厳密に縮小しない場合もHOLDします。これにより単独サンプラーのキー削減で共有元を捨てたり、ファイルサイズ増を「圧縮」と誤称しません。

## 実アプリゲートと限界

- Blender通常インポート（24fps・サブフレーム評価、座標変換 x,-z,y を逆変換）とGodot GLTFDocument（120fpsベイク・trimming=false・remove_immutable_tracks=false、AnimationPlayer.seek）で元候補を別々にインポート。元の各キー時刻・区間1/4,1/2,3/4・開始0と終了を観測します。最大2,048時刻。
- **1成分あたり許容0.0002 glTF units**。各必須アプリで元↔候補、元↔理想、候補↔理想の最大絶対差全てが許容内。モデルは厳密同値ですが、ネイティブ観測は有限点と浮動小数の許容検証。CUBIC通常インポート差を隠しません。Godotは元候補を同じ数のキーにベイクする例があり、GLBキー削減は実行時メモリ/速度削減を保証しません。
- 信頼できるGLB 2.0単独（JSON/BIN、16MiB以下）、単一アニメーション、最大16サンプラー/32ルートノード、各2–192キー、時刻0–60秒、有限float32値/接線、translationのみ。直接シーンルートの一意名付き三角メッシュ。スキン、階層、回転/scale、モーフ、画像/テクスチャ、外部URI・拡張・extras、sparse/stride/共有bufferView、バッファの不明データは対象外。元のアクセサ共有は許可しコピーオンライト。専用の1アクセサ＝1bufferView、4B整列と既知ゼロパディングのみ。静的メッシュバイトはそのまま、対応する参照番号/オフセットは変わります。
- 全例は自作の無音三角形プロップ。音声・外部資産なし。任意ゲーム/アニメーション編集状態・レンダリング画像・特殊インポート設定の同値を保証するものではありません。

## 既存との差分

glTFの定義はKhronosの[glTF 2.0 specification, animation and Appendix C](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)。Godotには[インポート/アニメーション設定](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/import_configuration.html)があり、[GLTFDocument](https://docs.godotengine.org/en/stable/classes/class_gltfdocument.html)はネイティブ取込み/ベイクを提供します。[Blender glTF addon](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html) もアニメーションを扱います。本ツールは既存GLBの全区間同値係数を先に厳密証明し、保護キー、共有アクセサ、BIN/GLBの実縮小と対象実機ゲートに限定するワークフローです。ClipTangentBerthは指定時間窓の切出し、CurveBakeBerthはGodot Curveキャッシュ解像度選択、PoseBranchは親階層変更で別処理です。一般的なキーフレーム最適化の全製品比較や独占的な新規性は主張しません。

## 検証

    python3 -B test_key_polynomial.py

独立Bernstein/De Casteljau評価による最少キー部分集合900例、4,483部分集合・58,466時刻照合。別のGLB180例全成立、13,810時刻を独立再評価。17不正入力を保留。実合成GLB7件、3 PASS/4 HOLD、成立計82キー・BIN1,568B・GLB1,072B削減。成立作例581軌道照合。実アプリは各作例レポートに観測最大値とサンプル時刻を記録。特にCUBICのBlender不一致とGodot専用の許容内差は別々の結論です。公式資料と実測はverification.json/各report.json。補助HTMLの図は理想曲線の可視化、ブラウザやGPU画素検証は行っていません。

MIT。
