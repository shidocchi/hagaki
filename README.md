# hagaki
addressee printer for Japanese postcard

## 概要

![役職あり](img/screenshot-20261208_161410.png)
![連名あり](img/screenshot-20261208_161539.png)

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
    - 私の知り合いにいないんですよ～長曾我部さんとか四月朔日さんとかいらっしゃったらほんとに申し訳ない
