# 第二周筆記

實作都在week2檔案中
## 字型變色
style="color:red;" or style="color:#0000ff;" 後面色碼

## 使鼠標移上去匯出現文字
title="I'm a tooltip"

屬性值應該始終被包括在引號內。
雙引號是最常用的，不過使用單引號也沒有問題。
Remark提示:在某些個別的情況下，比如屬性值本身就含有雙引號，那麼您必須使用單引號
## 可以使字型放大
style="font-size:60px;"

段落之間加上 hr 可以產生水平線
br 放在字之間,則可以強制換行
pre 取代 p 則是使用以你打的格式為主
## 可以加在body(整夜變色)或只是加在p or h使該段背景變色
style="background-color:powderblue;"
## 可以變字體
style="font-family:verdana;"
## 對齊方式
style="text-align:center;"

## 加在p後方
b - 粗體文字  
strong -重要文字 
i-斜體文字 
em -強調文字 
mark -標記文字
small -較小的文字 
del -刪除的文字
ins -插入文字
sub -下標文字
sup -上標文字

<!-- Remember to add more information here -->  註解幫助理解網頁

https://www.w3schools.com/html/html_quotation_elements.asp 引用(較少使用)

https://www.1keydata.com/css-tutorial/tw/border.php 邊框改變

## 內部改變(適用單個文件)寫在head內可以一次改變所有p or h顏色
```{r}
<style>
body {background-color: powderblue;}
h1   {color: blue;}
p    {color: red;} 
</style>
```
## 外部改變(適用多個文件)
```{r}
<link rel="stylesheet" href="styles.css">寫在head內,由文件一次控制多個網站
```
https://www.w3schools.com/html/html_css.asp 範例

border:12px solid powderblue;(邊框粗細和顏色)
padding: 40px;內距 改變字與框框的距離
margin: 40px;外距 改變2段標籤(字加框為一標籤)之間的距離

範例:https://www.branbibi.com/blog/s.php?n=css-note&tid=CSS_%E7%9A%84_margin_%E8%88%87_padding_%E6%9C%89%E4%BB%80%E9%BA%BC%E5%B7%AE%E5%88%A5

特殊符號範例:https://www.ucamc.com/e-learning/computer-skills/177-html-special-symbols.html

絕對網址與相對網址:https://www.cadch.com/modules/news/article.php?storyid=241

## 圖片:
src-指定圖像的路徑
alt-指定圖片的替代文字

ex:img src="img_chania.jpg" alt="Flowers in Chania"

每個表行都定義有一個tr標記。
每個表頭都有一個th標籤定義。
每個表數據/單元格都有一個td標籤定義 。

可改變表格樣式詳細看:https://www.w3schools.com/html/html_tables.asp

可輸入原件:https://www.w3schools.com/html/html_form_input_types.asp