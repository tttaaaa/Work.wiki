# WorkFlowy Top

WorlFlowyの活用方法や。実際に使ってみての問題点について記載する。

なお、カスタマイズするにあたって、以下を参考にした。
http://www.tjsg-kokoro.com

## WorkFlowyの魅力

### ファイル単位でないこと。
ファイル単位の場合、昔書いたものがどこにあるかわからなくなる、また、存在を忘れて失われしまうものが多かった。
しかし、ファイルという概念をなくし、必要な情報を一つに集中させた。これにより情報の管理、探索が非常に楽になった。

## カスタマイズ

### 背景・文字の変更

背景を変えるため、CSSをカスタマイズできるプラグインStylishをインストール。
URLは以下
https://addons.mozilla.org/ja/firefox/addon/stylish/

このプラグインはすでにWeb公開されているプラグインを検索できる。
一から全部作るほどデザインセンスはないため、プラグインを検索。
背景黒色が好きなため、matFlow.drakを採用。

ここに以下のカスタマイズを加えた。
文字の色を変更させるために、以下の変更を加えた。


```css
/* self add */
#documentView {

    font-family: Sana, Calibri, Trebuchet, Verdana, sans-serif;

}
.contentBold{
color:#00FFFF;
font-weight:normal;
}

.contentItalic{
color:#FF6347;
text-style:normal;
}


.contentUnderline{
    color: #7FFF00;
/*border-bottom: 2px #7FFF00 solid; */
text-decoration:none;
/* background-color:#7FFF00; */
}

.contentBold.contentItalic {
    font-size:large;
    background-color:Sienna;
    color:#FFFFFF;
}
    
```


### キーバインド？

### WorkFlowy専用FC

### 設定共有