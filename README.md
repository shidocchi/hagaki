# hagaki
addressee printer for Japanese postcard

![役職あり](img/screenshot-20261208_161410.png)
![連名あり](img/screenshot-20261208_161539.png)

```
$ python -m hagaki --help
usage: hagaki [-h] [--out OUT] [--csv CSV] [--page {a6,hagaki}] [--margin MARGIN] [--font {biz,ud,yu,yudb,hgsk,hgkk}] [--mono {biz,ud}] [--do {print,open}] [--adjust]

addressee printer for Japanese postcard

options:
  -h, --help            show this help message and exit
  --out OUT             output filename
  --csv CSV             input csvfile
  --page {a6,hagaki}    page size
  --margin MARGIN       margin mm
  --font {biz,ud,yu,yudb,hgsk,hgkk}
                        font
  --mono {biz,ud}       monospace font
  --do {print,open}     operation
  --adjust              put background for adjustment
```

## 概要

- はがき宛名印刷を行います

- Microsoft Wordのない環境でも印刷可能です
    - 住所データの読み込みにはcsv (BOMつきUTF8) を使用
    - PDF生成はfpdf2のFlexTemplateを使用

- 以下のフォントをテストに使用しています
    - Windows 11同梱のフォント
        - BIZ UD明朝
        - UDデジタル教科書体
        - 游明朝
    - Office同梱のフォント
        - HG正楷書体PRO
        - HG教科書体
    - フリー楷書体フォント
        - 英推楷書 https://www.ac-font.com/jp/detail_jb_007.php

## 注意点

- 4文字以上の苗字・名前に対して ValueError が出ます
    - 「なんちゃってジャスティフィケーション」なので3文字までしか対応してません
    - 私の知り合いにいないんですよー…長曾我部さんとか四月朔日さんとかいらっしゃったらほんと申し訳ない
