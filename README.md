# sabakanF

**写真から、3Dへ。3Dから、図面へ。**  
**From photographs to 3D models and measured drawings.**

考古学調査・遺跡測量・図面作成に携わりながら、写真整理、3D復元、作図を支えるソフトを個人開発しています。  
I build practical tools for photogrammetry, measured drawings, and photo workflows, informed by archaeological fieldwork in Japan.

**[海外向け / International — Fotogra 3D Surveying（Gumroad）](https://sabakanf.gumroad.com/l/fotogra3d)**  
**[国内向け / Japan — ふぉとぐら3D測図（BOOTH）](https://sabakanf.booth.pm/items/9199359)**

## Tools / 制作しているもの

| Tool | What it does / できること | Links |
| --- | --- | --- |
| **Fotogra 3D Surveying / ふぉとぐら3D測図** | 写真から3Dモデルを作り、計測・トレース・DXF出力へ。<br>Photogrammetry, measurement, tracing, and DXF export. | [Gumroad / EN](https://sabakanf.gumroad.com/l/fotogra3d) · [BOOTH / JP](https://sabakanf.booth.pm/items/9199359) · [紹介・動画](https://naonekosennsei.github.io/photogra3d-site/) |
| **AI_clip** | Illustratorのパスを枠や線で切り出し、編集できるデータに。<br>Extract and split editable vector paths in Illustrator. | [配布・利用条件 / Download & terms](https://github.com/naonekosennsei/AI_clip/releases) · [GitHub](https://github.com/naonekosennsei/AI_clip) |
| **Nyaw Name** | 現場写真の一括リネーム、RAW/JPEG照合、比較、PDF一覧出力。<br>Batch photo renaming, RAW/JPEG matching, comparison, and PDF contact sheets. | [Download](https://github.com/naonekosennsei/Nyaw_Name/releases) · [紹介・動画](https://naonekosennsei.github.io/Nyaw_Name_site/) · [GitHub](https://github.com/naonekosennsei/Nyaw_Name) |

## More tools / その他の制作物

図面作成や写真整理のために公開している小さなツールです。  
Smaller utilities for drawing and photo workflows.

| Tool / ツール | Purpose / 用途 |
| --- | --- |
| [**Illustrator 長さ・深さ計測 / Length & depth measurement**](https://github.com/naonekosennsei/-Measuring-length-and-depth-in-Illustrator) | Illustrator上で長さ・深さを計測する、考古学報告書の図面整理用スクリプト。<br>An Illustrator measurement script for archaeological report drawings. |
| [**3Dポリライン → 3Dスプライン / 3D polyline to spline**](https://github.com/naonekosennsei/Converting-3D-polylines-to-3D-splines-3D-3D-) | DXFの3Dポリラインからスプラインを作成するPythonツール。<br>A Python utility for converting 3D polylines in DXF files to splines. |
| [**PNG → JPG**](https://github.com/naonekosennsei/PNG_to_JPG.py) | PNGのスクリーンショットを、旧いCADでも取り込めるJPGへ変換。<br>Convert PNG screenshots to JPG for older CAD software. |

[**公開リポジトリ一覧 / Browse public repositories →**](https://github.com/naonekosennsei?tab=repositories&type=public)  
[過去の公開物：PhotoMet コミケ108版 / Earlier project: PhotoMet C108](https://github.com/naonekosennsei/Photomet_108comikeBan)

## Fotogra 3D Surveying / ふぉとぐら3D測図

**3Dモデルを作って、終わりにしない。**

写真から復元した3Dモデルに座標や尺度を合わせ、必要な線をトレースし、図面として使えるDXFへ。
遺構・遺物の記録からCADでの仕上げまでをつなぐ、Windows向けのフォトグラメトリ・測図ソフトです。

A Windows photogrammetry and surveying application that connects 3D reconstruction with drawing production: align coordinates and scale, trace the model, then export the linework to CAD.

- **3D復元 / Reconstruction** — 写真からメッシュ・テクスチャを生成。
- **座標・尺度 / Coordinates & scale** — マーカー・GCPによる座標合わせ。
- **作図 / Drawing** — 3Dモデル上のスプライントレース、レイヤー管理、断面作成。
- **出力 / Export** — SPLINE・PolylineのDXF出力、縮尺を指定した画像出力。

**[英語版を購入 / Get the English edition](https://sabakanf.gumroad.com/l/fotogra3d)** · **[日本語版を購入 / Get the Japanese edition](https://sabakanf.booth.pm/items/9199359)**  
[画面例・16本の操作動画 / Screenshots & tutorials (Japanese)](https://naonekosennsei.github.io/photogra3d-site/)

## AI_clip

**Illustratorの図面から、必要な部分を編集できるパスとして取り出す。**

指定した枠や切断線を使って、パスを切断・抽出するWindows向けツールです。
ベジェ曲線を曲線として扱い、切り出したデータを別のIllustratorドキュメントで編集できます。

A Windows tool for extracting and splitting Illustrator artwork into editable paths. Curves remain Bézier curves, and extracted artwork can be copied into another document.

[配布・動作環境・利用条件 / Download, requirements & terms](https://github.com/naonekosennsei/AI_clip/releases) · [操作デモ / Demo](https://www.youtube.com/shorts/T8HsTV4ypKA)

## Nyaw Name

**撮影後の大量の写真を、確認しながら整理する。**

Windows向けの写真整理アプリです。一括リネーム、RAW/JPEG照合、複数画像の比較、PDFコンタクトシート、EXIF情報の活用など、現場写真をまとめる作業を支援します。

A Windows photo workflow app for batch renaming, RAW/JPEG matching, side-by-side comparison, PDF contact sheets, and EXIF metadata tasks.

[ダウンロード / Download](https://github.com/naonekosennsei/Nyaw_Name/releases) · [紹介・操作動画 / Overview & tutorials (Japanese)](https://naonekosennsei.github.io/Nyaw_Name_site/)

---

**Fieldwork → Photos → 3D → Drawings**  
Archaeology · Surveying · Photogrammetry · CAD · Illustrator · DTP
