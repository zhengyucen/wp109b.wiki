window.innerHeight - 瀏覽器窗口的內部高度(包括滾動條)
window.innerWidth - 瀏覽器窗口的內部寬度(包括滾動條)

promt("") 可以彈跳出輸入框輸入

alert換行一樣用\n

setTimeout(myFunction, 3000); 3秒後執行myFunction
setInterval(myTimer, 1000); 1秒後執行

clearTimeout(myFunction)取消鬧鐘
clearInterval(myTimer)

cookie:https://www.w3schools.com/js/js_cookies.asp 通常搭配伺服端

JSON.stringify()物件變字串

var x=document.getElementsByClassName("intro");用來找class=intro的元素
getElementsByTagName 找段落
getElementById 找id

querySelector 取得第一個p id為intro
document.querySelectorAll("p.intro");

document.getElementById("demo").innerHTML = "Hello World!";給id=demo的元素文字

var element = document.getElementById("id01");
element.innerHTML = "New Heading"; 更改原本的標題

document.getElementById("p2").style.color = "blue"; 也可以改style
=document.querySelectorALL("#p2").style.color = "blue";

<h1 onclick="changeText(this)">Click on this text!</h1> 可以點擊文字觸發物件

<div onmouseover="mOver(this)" onmouseout="mOut(this)" 滑鼠進入滑鼠離開觸發程式
onmousedown="mDown(this)" onmouseup="mUp(this)" 點擊和放開來觸發程式

輸入你的名字: <input type="text" id="fname" onchange="myFunction()"> onchange 輸入結束時觸發程式

addEventListener() 方法:https://www.runoob.com/js/js-htmldom-eventlistener.html