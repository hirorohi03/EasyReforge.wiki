### 2025/09/21

- `Download\Stable-diffusion\NoobV\ObsessionV_v20.bat` のバージョンを更新しました。

### 2025/09/16

- `Download\Stable-diffusion\Illu\WaiNsfw_v15.bat` のバージョンを更新しました。

### 2025/07/12

- `Download\Lora\Illu_Char\Takopī_no_Genzai.bat` を追加しました。

### 2025/07/06

- ControlNet の AnyTest プリセットで `Sdxl/AnyTest_Dim64_v10` を使用するように変更しました。
	- EasyReforge の高速生成環境では LLLite ControlNet の AnyTest と相性が良いようで、Animagine や Pony に依存していない旧バージョンで打率が高く見えています。
		- [`anytest?_illustrious2`](https://huggingface.co/2vXpSwA7/iroiro-lora/commit/bb4a39142275ac975ae4e6a64d1df218f672e0f0) の LLLite 版がリリースされれば、そちらのほうが打率が高くなる可能性があります。
- スタイルのプリセットに `Illu HyDmd[4]: LCM, Beta` を追加しました。
	- **編集したスタイルが Update.bat で巻き戻ります。**  
	**スタイルを編集していた場合は `stable-diffusion-webui-reForge\sytles.csv` の横にある日付付きバックアップファイルからコピペして復元してください。**
- 以下のモデルを追加しました。
	- `Download\ControlNet\Sdxl\AnyTest_Dim64_v10.bat`
	- `Download\Stable-diffusion\NoobE\SmoothMixNoob_v30.bat`
	- `Download\Stable-diffusion\Illu\SmoothMixIlluNoob_v30.bat`

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2507/anytest.webp)

### 2025/06/15

- モデルや LoRA のダウンロード bat の追加や更新をしました。
	- `Download\Stable-diffusion\Illu\botan_v30.bat`
	- `Download\Stable-diffusion\Illu\copycatIllu_v70.bat`
	- `Download\Stable-diffusion\Illu\OneObsession_v14.bat`
	- `Download\Stable-diffusion\NoobE\LuminarQMixE_v71.bat`
	- `Download\Stable-diffusion\NoobV\LuminarQMixV_v71.bat`
	- `Download\Stable-diffusion\RowWeiV\RouWeiV_v08.bat`
	- `Download\Lora\Illu_Nsfw\OneFingerSelfieChallenge_Illu.bat`
- アップスケーラのモデルを 4種追加しました。  
`Download\All\ESRGAN.bat` ですべてダウンロードできます。
	- `Download\ESRGAN\2x-AnimeSharpV4_RCAN.bat`
	- `Download\ESRGAN\2x-AnimeSharpV4_Fast_RCAN_PU.bat`
	- `Download\ESRGAN\4x-UltraSharpV2.bat`
	- `Download\ESRGAN\4x-UltraSharpV2_Lite.bat`

### 2025/06/09

- ADetailer 用モデルの `Download\adetailer\segm\99coins_anime_girl_face_m_seg.bat` を追加しました。
- `sageattention` のために `torch` のバージョンを `2.7.0` から `2.7.1` に上げました。

### 2025/06/08

- 以下の Illustrious 系モデルのダウンロードに対応しました。  
`Download/Stable-diffusion/Illu/*.bat` でダウンロードできます。  
`Download/All/Stable-diffusion_Illu.bat` でまとめてダウンロードできます。
	- [`botan_v20.bat`](https://huggingface.co/KKTT8823/botan_illustrious)
	- [`copycatIllu_v60.bat`](https://huggingface.co/calculater/copycat-illustrious)
	- [`dupliCatFlat_v10.bat`](https://huggingface.co/calculater/dupli-cat_flat)
	- [`illustrious_v20.bat`](https://huggingface.co/OnomaAIResearch/Illustrious-XL-v2.0)
	- [`Quillworks_v15.bat`](https://huggingface.co/Shakker-Labs/Illustrious-Quillworks-V15)
	- [`songMix_v34.bat`](https://huggingface.co/yyy1026/songMix)
	- [`TanemoMix_v40.bat`](https://civitai.com/models/1297977?modelVersionId=1754256)
	- [`WaiNsfw_v14.bat`](https://civitai.com/models/827184?modelVersionId=1761560)
	- [`OneObsession_v13.bat`](https://civitai.com/models/1318945?modelVersionId=1840942)
- 以下の NoobE 系モデルのダウンロードに対応しました。  
	- [`Download\Stable-diffusion\NoobE\LuminarQMixE_v70.bat`](https://civitai.com/models/1616309?modelVersionId=1829221)
	- [`Download\Stable-diffusion\NoobE_Real\Featureless25DMix_v20.bat`](https://civitai.com/models/1133674?modelVersionId=1795934)
- 以下の NoobV 系モデルのダウンロードに対応しました。  
`Download/Stable-diffusion/NoobV/*.bat` でダウンロードできます。
	- [`CottonNoob_v40.bat`](https://civitai.com/models/1259226?modelVersionId=1830361)
	- [`LuminarQMixV_v70.bat`](https://civitai.com/models/1616309?modelVersionId=1829237)
- 以下の RouWeiE 系モデルのダウンロードに対応しました。  
`Download/Stable-diffusion/RowWeiE/*.bat` でダウンロードできます。
	- [`CalicoCatTower_v20.bat`](https://civitai.com/models/1294336?modelVersionId=1860525)
	- [`RouWeiE_v08.bat`](https://civitai.com/models/950531?modelVersionId=1832460)
- ADetailer モデルの [Anime NSFW Detection](https://civitai.com/models/1313556?modelVersionId=1863248) のダウンロードに対応しました。
	- `Download\adetailer\segm\AnimeNsfw_v40.bat`
- [`ReshapeBodyLeco`](https://huggingface.co/yyy1026/songMix/blob/main/ReshapedBody_LECO/ReadMe.txt) と [`AntiNoiseLeco`](https://huggingface.co/yyy1026/songMix/blob/main/AntiNoise_LECO/ReadMe.txt) のダウンロードに対応しました。
	- `Download\Lora\Noob_Bundle\songMixLeco.bat`
- 生成画像の最大サイズを `2048px` から `4096px` に増やしました。

### 2025/05/14

- モデルに `Download\Stable-diffusion\NoobE\plumMix_v10.bat` を追加しました。
	- HyperDMD 利用時は `LCM DDIM` の組み合わせが良さそうでした。

### 2025/05/13

- モデルに `Download\Stable-diffusion\NoobE_Real\DivingIL_RealAsian_v20.bat` を追加しました。
	- HyperDMD 利用時は `LCM Beta` か `LCM DDIM` の組み合わせが良さそうでした。

### 2025/05/06

- 以下のモデルのバージョンを更新しました。
	- `Download\Stable-diffusion\NoobE\CottonIllustrious_v20.bat`
	- `Download\Stable-diffusion\NoobE\songMix_v32.bat`
- 以下のダウンロードに対応しました。
	- `Download\Lora\Noob_Bundle\songMixLeco.bat`
	- `Download\VAE\Sdxl\songVae_v10.bat`
	- `Download\Stable-diffusion\NoobE\lillyMix_v11.bat`
	- `Download\Stable-diffusion\NoobE\viviMix_v12.bat`

### 2025/05/04

- インストール時の reForge 上書きチェックに、A1111 と Forge も追加しました。

### 2025/04/25

- 使い方に解説いただいた記事『[新環境構築にEasyReforge 使ったから自動的に入るやつ全部解説する](https://note.com/kagami_kami/n/n79f46bc6147b)』へのリンクを追加しました。
- 以下モデルのバージョンを更新しました。
	- `Download\Stable-diffusion\NoobE\songMix_v30.bat`
- 以下 LoRA のダウンロードに対応しました。
	- `Download\Lora\NoobE_Char\Gqux_GQ_bull_v10.bat`

### 2025/04/20

- Hires. fix で `TypeError: 'NoneType' object is not iterable` が発生する不具合を修正しました。
- TIPO の動作が遅い不具合を修正しました。

### 2025/04/14

- `NegPiP` と `CD Tuner` のバージョンを、`Settings`-`Defaults` で起動状態を設定するバージョンまで巻き戻しました。
	- `NegPiP` 左のチェックボックスで有効/無効を切り替えてから、`Settings`-`Defaults` の `Apply` で保存します。
![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Troubleshoot/NegPipUi.webp)

### 2025/04/13

- [reForge 本家の更新は終了](https://github.com/Panchovix/stable-diffusion-webui-reForge/discussions/354) しました。
	- 先日の大規模更新で少し前のバージョンにてリビジョンを固定済みですので、新しい環境が出てくるまで Noob や Illustrious 用の環境としてあるがままをご利用ください。

### 2025/04/10

- インストール手順に `Microsoft Visual C++ Redistributable` のインストールを追加しました。

### 2025/04/09

- 特定の環境で `python setup.py bdist_wheel did not run successfully.` のエラーでインストールに失敗する問題に対処しました。

### 2025/04/08

- 最小ダウンロード構成で Tile と Inpaint のコントロールネットモデルをダウンロードするようにしました。
- 生成した画像を Hires. fix するボタン (`Create an upscale version of...`) が、設定を保存するまでエラーになる問題を修正しました。

### 2025/04/06

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/NoobInpaint.webp)

- 『[お手軽インペイント書き換え](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/NoobInpaint.webp)』のチートシートを追加しました。
- `reForge` のインストール方法変更やパッチを含む大規模な更新です。
	- `Update.bat` の初回実行が失敗しても、もう一度 `Update.bat` を実行すると正常に更新できる場合があります。
	- **更新後に問題がある場合は、`stable-diffusion-webui-reForge/venv/` をリネームで退避して `Update.bat` で再更新してみてください。**
- Geforce RTX 50x0 と SageAttention に対応しました。
	- グラフィックスドライバの更新が必要になる可能性があります。
- Hires. fix でモデルを変更できない不具合に仮対処しました。
- インストール後にオフラインで利用できるようにしました。
- 高速化オプションを指定した `Reforge_Fast.bat` を追加しました。
- コントロールネットの [Noob インペイントモデル](https://huggingface.co/Wenaka/NoobAI_XL_Inpainting_ControlNet_Full)を追加しました。
	- `Download\ControlNet\NoobE\NoobE_Inpaint.bat`
- ControlNet のプリプロセッサに `inpaint_only_noobai_xl+lama`, `inpaint_only_noobai_xl`, `inpaint_noobai_xl` を追加しました。
- コントロールネットのプリセットに `AnyTest`, `Kataragi_Inpaint`, `Noob_Inpaint`, `Noob_Tile` を追加しました。
- モデルのダウンロードに対応しました。
	- 新しい Illustrious 系モデルを Cfg1 高速運用する際には、`LCM` & `ResSolver` などサンプラー & スケジューラを色々試してみてください。
	- `Download\Stable-diffusion\NoobE\CatTower_v12.bat`
	- `Download\Stable-diffusion\NoobE\CottonIllustrious_v10.bat`
	- `Download\Stable-diffusion\NoobE\NovaAnime_v60.bat`
	- `Download\Stable-diffusion\NoobE\SmoothMix.bat`
	- `Download\Stable-diffusion\NoobE_Unique\NovaFurry_v50.bat`
- モデルのバージョンを更新しました。
	- `Download\Stable-diffusion\NoobE\LibrasIllustriousXL_v50.bat`
	- `Download\Stable-diffusion\NoobE\songMix_v22.bat`
	- `Download\Stable-diffusion\NoobE_Real\PornMasterPro_v25.bat`
	- `Download\Stable-diffusion\NoobE_Unique\PVCStyleModelMovable_v13a.bat`
	- `Download\Stable-diffusion\NoobV\CatTowerV_v17.bat`
	- `Download\Stable-diffusion\NoobV\HikariNoob_v121.bat`
	- `Download\Stable-diffusion\NoobV\ObsessionV_v11.bat`
	- `Download\Stable-diffusion\NoobV\WaiShuffleNoobV_v20.bat`
- ADetailer の検出モデルを追加しました。
	- `Download\adetailer\segm\panties_seg_v3a.bat`

### 2025/04/05

- 何事もなければ明日、不具合対策で更新を止めていた `reForge` のバージョンを大幅に引き上げます。
	- **互換性のない変更になる可能性がありますので、心配な方は更新前にバックアップを取る、別フォルダに新規インストールするなどの対策をしてください。**
	- 通常の状態で Geforce RTX 50x0 に対応する見込みです。

### 2025/03/17

- `Download\Stable-diffusion\NoobE\TanemoMix_v20.bat` を追加しました。
- `Download\Stable-diffusion\NoobE\CottonNoob_v20.bat` のバージョンを更新しました。

### 2025/03/13

- `Download/Stable-diffusion/NoobE/` にある `songMix_v15` のバージョンを更新しました。
	- 軽く `<lora:NoobV065sHyperDmd:1>` を試した範囲では、`RES Solver & SGM Uniform` か `LCM & DDIM`あたりがオススメでした。

### 2025/03/07

- [TrainTrain](https://github.com/hako-mikan/sd-webui-traintrain) と [SuperMerger](https://github.com/hako-mikan/sd-webui-supermerger) を使えるように `Forge.bat` を追加しました。
	- TrainTrain の ADDifT は 1分で差分 LoRA を学習できます（Geforce RTX 3060 12GB）。
		- 『[交替直接差分学習法ADDifT(Alternating Direct Difference Training)の解説](https://note.com/hakomikan/n/n716397e39d56)』
		- 『[ADDifTの実践1](https://note.com/hakomikan/n/n2a00c2bb39af)』
	- 学習した LoRA は SuperMerger でモデルにマージできます。

### 2025/03/06

- `Download/Stable-diffusion/NoobE/` にある `songMix_v14` のバージョンを更新しました。
	- HyperDmd Cfg1 で使用する際には、`LCM` サンプラー & `DDIM` スケジューラと組み合わせてください。
- `Download\adetailer\segm\AnzhcHead-seg.bat` と `Download\adetailer\segm\AnzhcHeadHair-seg.bat` のリンク切れを修正しました。

### 2025/03/02

- `Download/Stable-diffusion/NoobE` に [`AniKawa`](https://civitai.com/models/1282887?modelVersionId=1447392) を追加しました。

### 2025/02/28

- `Download/Stable-diffusion/NoobE` の [`songMix_v12`](https://civitai.com/models/1286421?modelVersionId=1455149) を [`songMix_v13`](https://civitai.com/models/1286421?modelVersionId=1472562) に更新しました。

### 2025/02/25

- `Download/Stable-diffusion/NoobE_Real` に `UncannyValley_v10_LcmPolyexp` モデルを追加しました。
	- HyperDmd との併用では `LCM` & `Polyexponential` の相性が良さげでした。

### 2025/02/24

- スタイルで適用するクォリティタグを [NoobAI-XL User Manual](https://d0xb9r3fg5h.feishu.cn/docx/YpOQdtHTDoetcZxIO9fc33onnee) 準拠にしました。
	- `very awa, masterpiece, best quality, year 2024, newest, highres, absurdres, general, safe # explicit`（general は NoobAI、safe は TIPO のレーティングです）
	- スタイルを編集していた場合は巻き戻ります。お手数ですが `stable-diffusion-webui-reForge\sytles.csv` の横にある日付付きバックアップからコピペで復元してください。
- `Download/Stable-diffusion/NoobE` に [`songMix_v12`](https://civitai.com/models/1286421?modelVersionId=1455149) モデルを追加しました。
- 拡張機能に [sd-webui-pnginfo-beautify](https://github.com/bluelovers/sd-webui-pnginfo-beautify) を追加しました。

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/PngInfo.webp)

### 2025/02/23

- Geforce RTX 50x0 系を運良く入手できた方のための `Reforge_RTX50x0_PipTorch260Cu128.bat` を用意しました。
	- [PyTorch 2.6.0 CUDA 12.8 の torch と torchvision](https://huggingface.co/w-e-w/torch-2.6.0-cu128.nv) をインストールします。
	- **NVIDIA グラフィックスドライバのバージョンを `570.65` 以上にする必要があります。**
	- **私は Geforce RTX 50x0 を所持していないため、動作確認はできていませんが、Geforce RTX 3060 12GB ではとりあえず画像を生成できています。**  
	![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/Torch260Cuda128.png)
	- **[PyTorch 2.6.0 では ADetailer が動作しない問題があるそうです（3060 環境でも再現）。](https://note.com/198619891990/n/n609b398d7de2)**
	- 今のところは `Update.bat` 実行時にバージョンが巻き戻りますので、再実行してください。

### 2025/02/22

- ForgeCoupleによる 2枚目の猫の日画像を 1枚目のように調整する手順です。
	- [Twitter](https://x.com/Zuntan03/status/1893213352060416153)、[pixiv](https://www.pixiv.net/artworks/127508681)

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/CatDay_0.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/CatDay_1.webp)|
|:-:|:-:|

### 2025/02/21

- 『無料の [FramePlanner](https://frameplanner-e5569.web.app) で生成画像にセリフ付け』のチートシートを追加しました。

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/FramePlanner_0.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/FramePlanner_1.webp)|
|:-:|:-:|

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/FramePlanner.webp)

### 2025/02/20

- `CottonNoob_v10` モデルと、マンガ調にする `DoujinshiBooba` のダウンロードに対応しました。

とても簡単にセリフを付けられる [FramePlanner](https://frameplanner-e5569.web.app/) を [お試し](https://www.pixiv.net/artworks/127444721)。

[![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/4koma_w.webp)](https://www.pixiv.net/artworks/127444721)

### 2025/02/17

- [`DungeonSquadStyle_v30`](https://civitai.com/models/486237?modelVersionId=1399376) の [出力例](https://www.pixiv.net/artworks/127330900) です。
	- [リンク先](https://www.pixiv.net/artworks/127330900) のオリジナルサイズ画像を `PNG Info` にドラッグ＆ドロップすると、生成設定を確認できます。

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/pixelart_0_h.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/pixelart_1_h.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/pixelart_2_h.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/pixelart_3_h.webp)|
|:-:|:-:|:-:|:-:|

### 2025/02/16

-  NSFW なシチュエーションやプロンプトの相談に使えるローカル LLM チャットに、`MinstralNemoJaRp_v02` を追加しました。
	- ロールプレイモデルのため会話が多くなりがちですが、プロンプト指示である程度抑えられます。
	- 会話内容への制約が緩い気がします。
- `Download/Stable-diffusion/NoobE` にアニメモデルの [`AniKawa`](https://huggingface.co/Qnuk/Illustrious_Models_AniKawaXL) を追加しました。
- `Download/Lora/NoobE_Style` にドット絵スタイルの [`DungeonSquadStyle_v30`](https://civitai.com/models/486237?modelVersionId=1399376) を追加しました。
- [`MatureRitual_v03e`](https://civitai.com/models/994401?modelVersionId=1345769) を [`MatureRitual_v04`](https://civitai.com/models/994401?modelVersionId=1418875) に更新しました。
- Git がインストールされていない環境でインストールに失敗する不具合を修正しました。

### 2025/02/13

- NSFW なシチュエーションやプロンプトの相談に使える、ローカル LLM チャットを追加しました。
	- 画像を生成しながらチャットする場合は、`Llm/7GB_LumimaidMagnum_v4_Cpu.bat` や `Llm/4GB_BerghofNsfw_Cpu.bat` をご利用ください。
	- 画像を生成せずにチャットする場合は、`Llm/7GB_LumimaidMagnum_v4_Gpu.bat` や `Llm/4GB_BerghofNsfw_Gpu.bat` をご利用ください。
	- 倫理面へのこだわりが `LumimaidMagnum_v4` と `BerghofNsfw` で異なるようですので、話題に合わせて使い分けてください。
	- `*.gguf` ファイルを `Llm/99_ModelDragAndDrop_Cpu.bat` や `Llm/99_ModelDragAndDrop_Gpu.bat` にドラッグ＆ドロップすることで、お好みのモデルを利用できます。

### 2025/02/12

- reForge の最新版でランタイムエラーが発生するようですので、[昨日のリビジョン](https://github.com/Panchovix/stable-diffusion-webui-reForge/commit/8ac78f65c97908a25c3f47b5311cc7268ff79eea) に固定しました。
	- `RuntimeError: config[i] == get()->name() INTERNAL ASSERT FAILED at "..\c10\cuda\CUDAAllocatorConfig.cpp":229, please report a bug to PyTorch. Allocator backend parsed at runtime != allocator backend parsed at load time`

### 2025/02/09

- 生成画像を自動更新して表示する `GenImageViewer.bat` を追加しました。
	- `png` で生成する必要があります。
- TIPO 用の場所指定ワイルドカード `__tipo_location__` を追加しました。
- 生成画像のフォーマットを `webp` から `png` に変更しました。

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2502/location.webp)

### 2025/02/06

- プロンプトなどのメタ情報を残しながら `*.jpg` や `*.webp` に変換できる、[SdImageDiet](https://github.com/nekotodance/SdImageDiet) に対応しました。
	- `SdImageDiet.bat` を実行すると使えます。

### 2025/02/05

- 『TIPO で好みの画像を無限生成 複数キャラ編』のチートシートを追加しました。

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/TipoWildcardMulti.webp)

### 2025/02/04

- `buildin` の `sd-webui-lora-block-weight` が削除されたのに伴い `hako-mikan` をインストールするようにしました。
- `sd-webui-negpip`, `sd-webui-cd-tuner` のチェック状態が保存されない問題への対処のために、
- 不具合が修正されたので、`sd-forge-couple` の最新版を利用するように戻しました。

### 2025/02/03

- 『TIPO で好みの画像を無限生成』のチートシートを追加しました。
	- noob_1girl 画像からのキャラのプロンプトの取得は、ファイル名よりも PNG Info などで画像のメタ情報から取得したほうが楽です。
- 更新で編集したスタイルが巻き戻った場合は、stable-diffusion-webui-reForge\sytles.csv の横にある日付付きバックアップファイルからコピペして復元してください。

以下はチートシート画像内のテキスト欄の内容です。

モデルは矛盾のある TIPO プロンプトでも絵が崩れにくい NoobE 系モデルがおすすめです。  
右のスタイル欄で 『TIPO 1girl play [Sample] 📋』 を選択して 📋でサンプルプロンプトを貼り付けて TIPO を『有効化』して生成してみてください。

`<lora:NoobV065sHyperDmd:1>1girl, __tipo_1girl__, __tipo_play__, solo, masterpiece, newest, absurdres, highres, explicit,`  
↑ 『`TIPO 1girl play [Sample] 📋`』 `Model/wildcards/` にある `tipo_1girl.txt` と `tipo_play.txt` によるサンプルです。  
`tipo_1girl.txt` と `tipo_play.txt` の組み合わせから、TIPO によるプロンプト補完で幅広い画像が生成されます。

----
`<lora:NoobV065sHyperDmd:1>1girl, __1girl__, __play__, solo, masterpiece, newest, absurdres, highres, explicit,`  
↑ 『`TIPO 1girl play 📋`』 `Model/wildcards/` にある `1girl.txt` と `play.txt` に、好みのキャラとプレイのプロンプトを追加します。  
`1girl.txt` と `play.txt` を自分用に編集することで、お好みの画像を無限に生成できるようになります。 

`1girl.txt` は  `Sample/noob_1girl.bat` を実行してDLされた画像のファイル名や生成情報から、知っているキャラを `tipo_1girl.txt` を参考にしつつ追加します。  
作品名などのカッコ `(` `)` の前には `\`（バックスラッシュまたは円マーク）が必要 `\(` `\)`ですので、`PNG Info` などで生成情報からコピペしたほうが荒くです。

`tipo_1girl.txt` の最初のように LoRA のキャラ追加もできます。  
`Download\Lora\NoobE_Char\Medalist_HikaruKamisaki_v10.bat` で LoRA をダウンロード して、行頭の `#` を削除してコメントを解除すれば LoRA のキャラを試せます。

`2girls, {2$$__1girl__}, yuri` などとすることで、打率は落ちますがランダムな 2 キャラの組み合わせもできます。

----
`play.txt` は好きなプレイのプロンプトを、`tipo_play.txt` や気に入った画像などを参考にしつつ追加します。  
ネット上の好みのメタ情報付き画像から、キーとなるプロンプトを追加することもできます。

TIPO で補完する前提ですので、細かなプロンプトは不要です。  
こだわりのプロンプトを積み上げることもできますが、TIPO による変化の幅は狭まります（が、キャラが変わるだけでも新鮮です）。

`1girl.txt` や `play.txt` とは別のテキストファイルを用意して、使い分けたり組み合わせたりできます。

`(anime, anime coloring, anime screenshot: 1.2)`  
画風はモデルを差し替えたり、プロンプトで補助したりで変更できます。

----
`background, greyscale, monochrome, hair, eyes, multiple view, censor, pubic, testicles, pointy, elf`

`background`: `simple background` や `white background` を防ぐ  
`greyscale`, `monochrome`: モノクロ防止  
`hair, eyes`: 髪や目の色はキャラプロンプトで決める  
`multiple view`: コマ割り防止、`[1-5]koma` なんかもよい  
`censor, pubic, testicles, pointy, elf`: 勝手に修正や毛や玉やエルフ耳を追加しない

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/TipoWildcard.webp)

### 2025/02/02

- ワイルドカードの `__noob_1girl__` の生成画像をダウンロードする `Sample/noob_1girl.bat` を追加しました。

|![](https://yyy.wpx.jp/EasyReforge/noob_1girl_grid0.webp)|![](https://yyy.wpx.jp/EasyReforge/noob_1girl_grid1.webp)|![](https://yyy.wpx.jp/EasyReforge/noob_1girl_grid2.webp)|![](https://yyy.wpx.jp/EasyReforge/noob_1girl_grid3.webp)|
|:-:|:-:|:-:|:-:|

### 2025/02/01

- [Emanon さんの LoRA](https://huggingface.co/Emanon14/LoRA) を一括ダウンロードする `Download/Lora/Noob_Bundle/Emanon.bat` を追加しました。
- ワイルドカードに [Laxhar/noob-wiki](https://huggingface.co/datasets/Laxhar/noob-wiki) の 1girl ソロ画像 100枚以上でフィルタした `noob_1girl.txt` を追加しました。
	- `1girl, __noob_1girl__,` などでご利用ください。
- モデルに `MatureRitual_v03e`, `LuminarQMix_v11`, `CopycatMr_v10` を追加しました。
- モデルの `PornMasterPro_v15`, `HikariNoob_v11` を更新しました。

### 2025/01/22

- `Reforge.bat` の起動オプションから、低 VRAM 環境で OoM を引き起こすことがある `--cuda-stream` を削除しました。

### 2025/01/21

- `MatureRitual_v20` を追加しました。

### 2025/01/20

- ControlNet の inpaint と anytest を txt2img で組み合わせた、img2img より自由度の高い書き換え手法に対応しました。
	- [Pony での同様の手法](https://x.com/Zuntan03/status/1799226583590547912) を Noob でも扱えるようにしました。
	- 例以外にも表情差分、衣装差分、剥ぎコラなどが可能です。

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/Txt2ImgInpaint.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/Txt2ImgInpaint_Lama.webp)|
|:-:|:-:|

- `EasyReforge/Update_DisableMinimumDownload.bat` で更新時の最小ダウンロードを無効化できるようにしました。
	- 元に戻すには `EasyReforge/Update_EnableMinimumDownload.bat` です。

### 2025/01/19

- NoobV モデルの `ElMichael_v10` と `ZipanoobDmd_v11` を追加しました。
- ControlNet モデルの `AnyTest_PonyDim256_v40` と `Inpaint_Kataragi` を追加しました。
- [モノを消す](https://x.com/Zuntan03/status/1660197068143747077) `LamaCleaner.bat` と、メタ残しモザイク付与の `Mosaic.bat` を追加しました。

### 2025/01/17

- ControlNet に `NoobE_Tile` を追加しました。
- `Hires CFG Scale` の初期値を `0` に変更しました。

### 2025/01/14

- 以下のモデルのバージョンを更新しました。ダウンロード時のストレージ消費にご注意ください。
	- NoobE: `copycatNoob_v11`, `HarmoniqMixSpoE_v11`, `momiziNoob_v31`, `NtrMix_vXIII`, `Obsession_v31`, `WaiShuffleNoob_v20`, `PornMasterPro_v10`, `PVCStyleModelMovable_v12`
	- NoobV: `CatTower_v15`, `copycatNoobV_v101`, `HarmoniqMixSpo_v30`, `HikariNoob_v101`, `ObsessionV_v10`, `susamixV_v40`, `NoobAiVPred_v10`, `PVCStyleModelMovableV_v10`

### 2025/01/13

- ['PuLIDMode' is not defined.](https://github.com/Panchovix/stable-diffusion-webui-reForge/issues/236) の不具合対処のため、reForge を 2025/01/10 バージョンに固定しました。
	- 修正されたので最新を追うように戻しました。
- `Hires CFG Scale` の追加に対応しました。デフォルト設定で崩れていた絵が修正されます。  
![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2501/HiresCfg.webp)
- TIPO のモデルを `TIPO-200M-ft2-F16.gguf` に更新しました。

### 2024/12/03

- [HarmoniqMixSpoE_v10](https://huggingface.co/hybskgks28275/HarmoniqMix_ePred_v1.x), [ColourfulTart_v10](https://civitai.com/models/997743?modelVersionId=1118059) のダウンロードに対応しました。
- VAE の [XlVaeC_f2](https://civitai.com/models/152040?modelVersionId=719135), [AaaAnime_v15](https://civitai.com/models/888145?modelVersionId=1042046) のダウンロードに対応しました。
- ControlNet の `NoobE_LineartRealistic`, `NoobE_MangaLine`, `NoobE_Openpose_pre`, `NoobE_ScribbleHed`, `NoobE_ScribblePidinet`, `NoobE_SoftedgeHed` のダウンロードに対応しました。
	- `Download/All/ControlNet_NoobE.bat` でまとめてダウンロードできます。
- [TIPO](https://x.com/Zuntan03/status/1859018166770520479) でスポーツを指定するといろんな競技になるらしいので試してみました。
	- (sports ware, alternate costume, playing sports: 1.3) と競技名は未指定です。
	- 競技の偏りに対しては Ban tags で対処できます。
	- ついでにリアル系のモデルやプロンプトを、NoobE の新プリセットでお試しです。

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2412/sports_0_4K.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2412/sports_1_4K.webp)|
|:-:|:-:|
|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2412/sports_2_4K.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2412/sports_3_4K.webp)|

### 2024/12/02

- EasyReforge で使用する reForge のブランチを `dev` から `main` に変更しました。
	- `dev` の ControlNet のマスクが効かない不具合を回避できますが、他の機能に問題がある可能性もあります。
	- `dev` にしたい場合は `Reforge/` にある `ReforgeSwitchDev.bat` で戻せます。  
	`main` にしたい場合は `ReforgeSwitchMain.bat` です。
- ControlNet の `NoobE_Canny`, `NoobE_DepthMidas_v11`, `NoobE_LineartAnime`, `NoobE_NormalMidas` を fp16 版に変更しました。

### 2024/12/01

- Windows の長いパス対応が無効だと、Huggingface からのバンドルダウンロードに失敗する場合があります。
	- `Download/Lora/Noob_Bundle/*.bat` によるダウンロードに失敗する場合は、Windows の管理者権限で `EasyTools/EnableLongPaths.bat` を実行してください。
- [NoobAiEpsilonPred_v11](https://huggingface.co/Laxhar/noobai-XL-1.1), [NonameMixL_v11](https://huggingface.co/Emanon14/NONAMEmix_v1), [NtrMix_v40](https://civitai.com/models/926443?modelVersionId=1061268), [WaiShuffleNoob_v10](https://civitai.com/models/989367?modelVersionId=1108388), [PornMasterPro_v02](https://civitai.com/models/80473?modelVersionId=1115553), [CatTower_v12](https://civitai.com/models/920709?modelVersionId=1108042), [susamixV_v31](https://civitai.com/models/944769?modelVersionId=1114026) のダウンロードに対応しました。
- 「NegPiP が効いてないかも？」の声を見かけたので確認しました。
	- 2列目で帽子がなく、3~4列目にあれば効果があります。
	- モデルなどによって効果にバラツキがあり、運が悪いと効果なしに見えちゃうかもですね。
	- V-Pred の方が効果が安定してる感があります。
	- 高速化 LoRA 利用環境での確認です。

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/Noob/NegPipNoobE_4K.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/Noob/NegPipNoobV_4K.webp)|
|:-:|:-:|

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2412/NegPipUi.webp)

### 2024/11/30

- [NonameMix_v11](https://huggingface.co/Emanon14/NONAMEmix_v1) のダウンロードに対応しました。
- Tagger によるタグ付けに対応しました。
	- 新しい `WD EVA02-Large Tagger v3` や、e621 タグの `Z3D-E621-Convnext` も使えます。

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2411/Tagger.webp)

### 2024/11/29

- `NoobAiVPred_v065s` や派生モデルを高速化する [NoobV065sHyperDmd](https://huggingface.co/Zuntan/NoobHyperDmd) に対応しました。
	- `Advanced Model Sampling` を有効にして、NoobV 系モデルと `NoobV` プリセットでご利用ください。

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/Reforge_02_VPred.webp)  |![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/VpredZtsnr.webp)|
|:-:|:-:|
|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/NoobV065s0_4K.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/NoobV065s1_4K.webp)|

### 2024/11/27

- [illusobV_v165s](https://civitai.com/models/916130?modelVersionId=1094356) のダウンロードに対応しました。

### 2024/11/26

- [nashikone/iroiroLoRA](https://huggingface.co/nashikone/iroiroLoRA) の LoRA バンドルのダウンロードに対応しました。
- [HarmoniqMixSpo_v22](https://huggingface.co/hybskgks28275/HarmoniqMix_vPred_v2.x) のダウンロードに対応しました。

### 2024/11/25

- [illusobV_v16](https://civitai.com/models/916130?modelVersionId=1094353) のダウンロードに対応しました。

### 2024/11/24

- [NoobAiVPred_v065s](https://civitai.com/models/833294?modelVersionId=1093948), [NonameMix_v10](https://huggingface.co/Emanon14/NONAMEmix_v1) のダウンロードに対応しました。
- [追加データのダウンロード](https://github.com/Zuntan03/EasyReforge/#追加データのダウンロード) に `Download/` 直下にある `bat` ファイルの説明を追加しました。

### 2024/11/23

- [mokyu2106/iroiro_data](https://huggingface.co/datasets/mokyu2106/iroiro_data) の Noob で使える LECO をダウンロードする `Download/Lora/Noob_Leco/MokyuLeco.bat` を追加しました。
	- NoobE と NoobV の両方で使えます。
	- Erase LECO ですので、LoRA ファイル名先頭のトリガーワードをプロンプトに追加し、LoRA 定義では `-10` ~ `-20` といった大きめの強度を指定します。
- デフォルトで CUDA メモリ最適化オプションを有効にして、`Reforge_CudaMemOpts.bat` を削除しました。
	- CUDA メモリ最適化オプションで問題が発生する場合は `Reforge_NoOptions.bat` をご利用ください。

### 2024/11/22

- [HarmoniqMixSpo_v21](https://huggingface.co/hybskgks28275/HarmoniqMix_vPred_v2.x),[illusobV05_v11](https://civitai.com/models/916130?modelVersionId=1069801) のダウンロードに対応しました。

### 2024/11/21

- [HarmoniqMixSpo_v20](https://huggingface.co/hybskgks28275/HarmoniqMix_vPred_v2.x), [HikariNoob_v065](https://huggingface.co/RedRayz/hikari_noob_0.6.5), [ObsessionV_v01](https://civitai.com/models/820208?modelVersionId=1080860) のダウンロードに対応しました。

### 2024/11/20

- ドキュメントに『[トラブルシューティング](https://github.com/Zuntan03/EasyReforge/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0)』を追加しました。
- 『[ずっと遊べる TIPO のススメ](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/Reforge_01_Tipo.webp)』を公開しました。

TIPO でのバリエーション生成

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/TipoGrid0_4K.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/TipoGrid1_4K.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/TipoGrid2_4K.webp)|
|:-:|:-:|:-:|

### 2024/11/19

- Civitai からの DL ができない不具合を修正しました。
- プリセットに `DMD2[4]: DPM++ 2S a, SGM Uniform 📋↙` を追加しました。
- [HarmoniqMixSpoEx_v11](https://huggingface.co/hybskgks28275/checkpoint) のダウンロードに対応しました。
- ダークテーマを設定する起動オプションサンプルの `Reforge_ArgSample_DarkTheme.bat` を追加しました。

### 2024/11/18

- [NoobAiVPredIterComp_v06](https://civitai.com/models/935739?modelVersionId=1071682), [copycatNoobV_v06](https://civitai.com/models/894218?modelVersionId=1073042) のダウンロードに対応しました。
- [sd-webui-ar](https://github.com/alemelis/sd-webui-ar) を [sd-webui-ar-plusplus](https://github.com/altoiddealer/--sd-webui-ar-plusplus) に変更しました。
- [sd-webui-lora-block-weight](https://github.com/hako-mikan/sd-webui-lora-block-weight) を [sd-webui-lora-block-weight-reforge](https://github.com/Panchovix/sd-webui-lora-block-weight-reforge) に変更しました。

[NoobAiVPred_v06](https://civitai.com/models/833294?modelVersionId=1070239) と [HarmoniqMixSpo_v11](https://huggingface.co/hybskgks28275/checkpoint) のサンプラ・スケジューラ例

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2411/NoobAiVPred_v06-Sampler1_2.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2411/HarmoniqMixSpo_v11-Samper1_2.webp)|
|:-:|:-:|
|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2411/NoobAiVPred_v06-Sampler0_2.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/log/2411/HarmoniqMixSpo_v11-Samper0_2.webp)|


### 2024/11/17

- [NoobAiVPred_v06](https://civitai.com/models/833294?modelVersionId=1070239), [HarmoniqMixSpo_v11](https://huggingface.co/hybskgks28275/checkpoint) のダウンロードに対応しました。
- スタイルの運用を変更しました。
- UI の日本語併記を有効にしました。
	- UI の日本語併記を止めるには `Settings` にある `Bilingual Localization` の `Localization file` を `None` にして、`Apply settings` と `Reload UI` をしてください。
- 拡張機能の [Sigmas merge](https://github.com/Panchovix/reForge-Sigmas_merge) を追加しました。
- 画像の出力先フォルダを `Output/Reforge` から `OutputReforge` に変更しました。
	- 古い `Output/` は不要ですので削除してください。

### 2024/11/16

- サンプル画像を `Samples/` に含めます。  
**サンプル画像を `PNG Info` の `Send to txt2img` で読み込んだ際には、スタイル欄が空欄であることを確認してください。**  
ADetailerやAdvanced Model Sampling for reForgeの設定が、`Send to txt2img` では有効にならない点もご注意ください。
- 直近の [Forge Couple の更新](https://github.com/Haoming02/sd-forge-couple/commit/3925bc756e6bb221ee2b6326aea1594d40519953) でエラーが発生していたため巻き戻しました。
- バッチ生成時に同一シードになっていた問題を修正しました。
- HarmoniqMix_v10 のパス変更に対応し、HarmoniqMixSpo_v10 を追加しました。
- NoobV に [PersonalMergeVLow_v05](https://civitai.com/models/835655?modelVersionId=1064266) と [PersonalMergeVNormal_v05](https://civitai.com/models/835655?modelVersionId=1065716)を追加しました。  
**Low は高速化 LoRA の dmd2XL は不要です。** 生成情報付きサンプル  
![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/NoobVPersonalMergeV_v05_0.webp)
- NoobE に [PVCStyleModelMovable_v10](https://civitai.com/models/338712?modelVersionId=1026901) を追加しました。生成情報付きサンプル  
![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobE_Unique/PVCStyleModelMovable_v10_0.webp)
- 上記サンプルで意図的に入力したプロンプトは `santa costume, fashion magazine cover, night, snow` のみで、あとはワイルドカードと TIPO 補完です。

### 2024/11/15

- EasyReforge 公開

柔軟なスタイル選択

![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobV/NoobVMixStyle.webp)

|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobE/NoobEMixStyle0.webp)|![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/NoobE/NoobEMixStyle1.webp)|
|:-:|:-:|
