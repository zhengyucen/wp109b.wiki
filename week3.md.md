## id 選擇器可以為標有特定 id 的 HTML 元素指定特定的樣式。id只能有一個,也可以指定特定的HTML元素使用id。
```{r}
#pjj1
{text-align:center;
 color:red;}
p#wolf
{text-align:center;
 color:red;}
```

## class 選擇器用於描述一組元素的樣式，class 選擇器有別於id選擇器，class可以在多個元素中使用。也可以指定特定的HTML元素使用class。
```{r}
.center {text-align:center;}
p.center {text-align:center;}>>只有p受影響
```
## *則代表全部節點套用
```{r}
* {text-align: center;
   color: blue;}
```
## 可以用,來一次改變多個節點
```{r}
h1, h2, p {text-align: center;
           color: red;}
```
## 可以在最後面條透明度或是另外寫一條
```{r}
div {background-color: green;
     opacity: 0.3;}
background: rgba(0, 128, 0, 0.3)
```
## 背景圖可以套用在個個節點
```{r}
body {background-image: url("bgdesert.jpg");}
p {background-image: url("paper.gif");}
```
## 圖繪填滿背景,不一定好看,所以可以用repeat
詳細例子:https://www.runoob.com/css/css-background.html

圖像只在水平方向平鋪:background-repeat: repeat-x;

圖像不重複:background-repeat: no-repeat;

圖像只在右上角(要先no repeat):background-position: right top;

邊框設計:https://www.w3schools.com/css/css_border.asp

## 字形設計:https://www.w3schools.com/css/css_text.asp

text-transform: uppercase;全大寫

text-transform: lowercase;全小寫

text-transform: capitalize;第一個字母大寫

h1 {text-shadow: 2px 2px red;}第一個是斜體程度,第二個是凸出程度

字形改變:https://www.w3schools.com/css/css_font_websafe.asp

外掛程式:https://www.w3schools.com/css/css_icons.asp

* a:link - 正常，未訪問過的鏈接

* a:visited - 用戶已訪問過的鏈接

* a:hover - 當用戶鼠標放在鏈接上時

* a:active - 鏈接被點擊的那一刻

* a:hover 必須跟在a:link 和a:visited後面

* a:active 必須跟在a:hover後面

* a:link {color: red;}

* a:visited {color: green;}

* a:hover {color: hotpink;}

* a:active {color: blue;}

list前面圖案:https://www.w3schools.com/css/css_list.asp

定位:https://www.w3schools.com/css/css_positioning.asp

* static:HTML 元素的默認值，即沒有定位，遵循正常的文檔流對象。

* fixed:元素的位置相對於瀏覽器窗口是固定位置。即使窗口是滾動的它也不會移動

* relative:相對定位元素的定位是相對其正常位置。

* absoulte:絕對定位的元素的位置相對於最近的已定位父元素，如果元素沒有已定位的父元素，那麼它的位置相對於<html>

* sticky:它的行為就像position:relative;而當頁面滾動超出目標區域時，它的表現就像position:fixed;

* 後代選擇器(以空格  分隔)

* 子元素選擇器(以大於>號分隔）

* 相鄰兄弟選擇器（以加號+分隔）

* 普通兄弟選擇器（以波浪號～分隔）
https://www.runoob.com/css/css-combinators.html