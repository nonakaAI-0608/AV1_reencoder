# AV1_reencoder（動画 再エンコード・安全置換ツール）

動画（MP4 / M4V / MKV）を ffmpeg で HEVC または AV1 に再エンコードし、完了・検証後に元のファイルと置き換える Windows 向け GUI ツールです。CPU（libx265 / SVT-AV1）と GPU（NVEnc / QSV / AMF）に対応しています。

## 必要なもの
- Windows 10 / 11
- [ffmpeg](https://ffmpeg.org/download.html)（libx265 / libsvtav1 を含むビルド。例：gyan.dev の full build）
- **ffprobe（必須）**：置き換える前の検証に使います。通常は ffmpeg に付属しています。`ffmpeg.exe` と同じフォルダに置いてください。
- ソース版のみ：Python 3.10 以降（python.org 版、Python Launcher を含める）

ffmpeg / ffprobe は同梱していません。

## インストール
### EXE 版（おすすめ・Python 不要）
1. [Releases](https://github.com/nonakaAI-0608/AV1_reencoder/releases/latest) から `AV1_reencoder_vX.Y.Z_exe.zip` をダウンロードして展開します。
2. `AV1_reencoder.exe` を起動し、「FFmpeg」タブで `ffmpeg.exe` を指定して「動作確認」を押します。

### ソース版
1. Releases の「Source code (zip)」をダウンロードして展開するか、`git clone` します。
2. （任意）依存ライブラリを入れます：`py -3 -m pip install -r requirements.txt`
   - tkinterdnd2：ドラッグ＆ドロップ
   - psutil：一時停止と、Amatsukaze の動作確認
3. `AV1_reencoder_起動.bat` で起動し、「FFmpeg」タブで `ffmpeg.exe` を指定して「動作確認」を押します。

## 置き換え前の検証
元のファイルに触る前に出力を調べ、問題があれば置き換えずに「失敗」とします。元のファイルはそのまま残り、理由は `AV1_reencoder_error.log`（EXE または `AV1_reencoder.py` と同じフォルダ）に書かれます。

| 元の動画の中身 | 扱い |
|---|---|
| メインの映像 | 再エンコード |
| 2本目以降の映像、音声、字幕、MKV の添付（字幕用フォントなど） | そのままコピー |
| カバー画像、チャプター、タイムコード | 引き継ぐ |
| その他のデータ（センサーの記録など） | 引き継げないため、**変換せず「失敗」** |

- **長さ**：出力が元より 2 秒を超えて短いときは置き換えません（短い動画では長さの 10%、最低 0.5 秒）。長さが分からない動画は変換しません。
- **破損**：途中で切れている、壊れたデータがある、と ffmpeg が報告した動画は「失敗」になります。再生して気にならない程度の乱れでも「失敗」になることがあります。
- **容量**：変換後のほうが大きい場合は置き換えません。

バックアップは、「元ファイルの扱い」タブの「置き換える前に、元のファイルを .bak として残す」をオンにすると作られます。既にある `.bak` は消さず、`動画.mkv.2.bak` のように空いている名前を使います。初期設定はオフです。大事な動画では、オンにして出来上がりを確かめてください。

処理中にウィンドウを閉じようとすると確認が出ます。終了を選ぶと、ffmpeg を止めて一時ファイルを消してから閉じます。

## GPU エンコード
「コーデック」には、その PC で実際に使える GPU エンコーダーだけが表示されます。「FFmpeg」タブの「動作確認」で、使えない理由も確認できます。

| コーデック | アニメの初期値 | 実写の初期値 |
|---|---|---|
| HEVC (NVEnc) | p6 / CQ23 | p5 / CQ25 |
| AV1 (NVEnc) | p6 / CQ30 | p5 / CQ32 |
| HEVC (QSV) | slower / ICQ23 | slow / ICQ25 |
| AV1 (QSV) | slower / ICQ26 | slow / ICQ28 |
| HEVC (AMF) | quality / QP22 | balanced / QP24 |
| AV1 (AMF) | quality / QP100 | balanced / QP110 |

CPU より速い代わりに、同じ見た目では容量が大きめになりがちです。実機で動作を確認したのは **NVEnc の HEVC だけ**です。QSV・AMF・NVEnc の AV1 は未確認で、初期値は目安です。

## 容量の目安
「変換後の容量を見積もる」を押すと、動画の 3 か所を 8 秒ずつ試しに変換し、変換後の容量と削減率の目安を表示します。場面によって圧縮率が大きく変わる動画では、誤差が大きくなります。

## 知っておいてほしいこと
- `.m4v` は、拡張子を変えずに MP4 形式で書き出します。HEVC / AV1 の `.m4v` は、古い機器や一部のプレーヤーで再生できないことがあります。
- 置き換えない設定では、同じ名前の出力（`_x265` などが付いたファイル）が既にあると上書きします。
- 強制終了や Windows のシャットダウンでは、一時ファイル（`.__reencode_tmp`）が残ることがあります。

## データの保存場所
設定・一覧・処理済みの履歴は `%LOCALAPPDATA%\MP4_x265_Reencoder\` に保存されます。

## ライセンス
MIT License（[LICENSE](LICENSE)）。ffmpeg はそれぞれのライセンスに従います（同梱していません）。
