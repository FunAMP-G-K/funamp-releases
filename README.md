# FunAMP Cue for Windows

[公式ダウンロードページ](https://lp.funamp.jp/products/download/cue) で配布状況をご確認ください。

このリポジトリは Windows 用インストーラーと同梱ソフトウェアの配布用です。ダウンロードは無料です。インストールによって有料契約が始まることはありません。

## ファイルの確認

1. 公式ページに掲載されたバージョンと同じ [GitHub Release](https://github.com/FunAMP-G-K/funamp-releases/releases) を選びます。
2. Windows PowerShell で `Get-FileHash -Algorithm SHA256 -LiteralPath 'ダウンロードしたファイルのパス'` を実行します。
3. 表示された値が公式ページとリリースの SHA256SUMS の両方に一致することを確認します。不一致の場合は実行しないでください。

## 同梱ソフトウェア

FFmpeg は独立した実行ファイルとして動作します。FFmpeg の対応ソース、上流の署名、構築手順、ライセンス、第三者通知は対象版のリリースの添付ファイルから取得できます。GitHub が自動生成する Source code はこの配布ページの原稿です。

各ソフトウェアのライセンスが認める改変・再配布などの権利は制限されません。FunAMP Cue 本体のソースコードは非公開です。

