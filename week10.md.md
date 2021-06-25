## 瀏覽器窗口的內部高度(包括滾動條)
```{r}
window.innerHeight 
```
## 瀏覽器窗口的內部寬度(包括滾動條)
```
```{r}
window.innerWidth
```
## 可以彈跳出輸入框輸入
```{r}
promt("") 
```
alert換行一樣用\n
## 3秒後執行myFunction
setTimeout(myFunction, 3000); 
## 1秒後執行
setInterval(myTimer, 1000); 

## 取消鬧鐘
clearTimeout(myFunction)
clearInterval(myTimer)
## 通常搭配伺服端
cookie:https://www.w3schools.com/js/js_cookies.asp \
## 物件變字串
JSON.stringify()
## 用來找class=intro的元素
var x=document.getElementsByClassName("intro");
## 找段落
getElementsByTagName 
## 找id
getElementById

## 取得第一個p id為intro 
querySelector 
document.querySelectorAll("p.intro");

## 給id=demo的元素文字
document.getElementById("demo").innerHTML = "Hello World!";

##  更改原本的標題
```{r}
var element = document.getElementById("id01");
element.innerHTML = "New Heading"; 
```
## 也可以改style
```{r}
document.getElementById("p2").style.color = "blue"; 
=document.querySelectorALL("#p2").style.color = "blue";
```
## 可以點擊文字觸發物件
```{r}
<h1 onclick="changeText(this)">Click on this text!</h1> 
```
## 滑鼠進入滑鼠離開觸發程式 點擊和放開來觸發程式
```{r}
<div onmouseover="mOver(this)" onmouseout="mOut(this)" 
onmousedown="mDown(this)" onmouseup="mUp(this)" 
```
##  onchange 輸入結束時觸發程式
```{r}
輸入你的名字: <input type="text" id="fname" onchange="myFunction()">
```

## 監聽事件
詳細方法:https://www.runoob.com/js/js-htmldom-eventlistener.html