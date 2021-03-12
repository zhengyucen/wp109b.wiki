id 選擇器可以為標有特定 id 的 HTML 元素指定特定的樣式。id只能有一個,也可以指定特定的HTML元素使用id。
#pjj1
{text-align:center;
 color:red;}
p#wolf
{text-align:center;
 color:red;}

class 選擇器用於描述一組元素的樣式，class 選擇器有別於id選擇器，class可以在多個元素中使用。也可以指定特定的HTML元素使用class。
.center {text-align:center;}
p.center {text-align:center;}>>只有p受影響

*則代表全部節點套用
* {text-align: center;
   color: blue;}

可以用,來一次改變多個節點
h1, h2, p {text-align: center;
           color: red;}