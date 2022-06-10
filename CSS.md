# 簡介
**階層式樣式表**(**C**ascading **S**tyle **S**heets, **CSS**)是一種用來為結構化文件(如HTML或XML應用)添加樣式(字型、間距和顏色等)的電腦語言，由[W3C](https://zh.wikipedia.org/zh-tw/W3C)定義和維護。
## 範例
```
body {
background-color:black;
}

h1 {
text-align: center;
color:white;
}

p {
text-align: left;
color:white;
}
```
[應用在網頁的樣子](https://dallas145.github.io/wp110b/homework/example/ex1.html)

## 在HTML中引入CSS的方式
### 內聯方式
直接在HTML標籤中的` style `屬性中添加CSS。
```
<!DOCTYPE html>
<html>
<head>
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>

<div style="background-color:red">
<p>文字</p>
</div>

</body>
</html>
```
[網頁範例](https://dallas145.github.io/wp110b/homework/example/ex2.html)

### 嵌入方式
在HTML頭部中的` <style> `標籤下寫CSS代碼。
```
<!DOCTYPE html>
<html>
<head>
<style>
body {
background-color:black;
}

h1 {
text-align: center;
color:white;
}

p {
text-align: left;
color:white;
}
</style>
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>
<p>文字</p>

</body>
</html>
```
[網頁範例](https://dallas145.github.io/wp110b/homework/example/ex1.html)

### 外部連結CSS
使用HTML頭部的` <head> `標籤引入外部的CSS檔案。
```
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" type="text/css" href="ex.css">
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>

<p>文字</p>

</body>
</html>
```
[網頁範例](https://dallas145.github.io/wp110b/homework/example/ex3.html)

### 導入CSS
使用CSS規則引入外部CSS檔案
```
<!DOCTYPE html>
<html>
<head>
<style>
@import url(ex.css);
</style>>
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>

<p>文字</p>

</body>
</html>
```
[網頁範例](https://dallas145.github.io/wp110b/homework/example/ex4.html)

--------
#### [範例原始碼](https://github.com/dallas145/wp110b/tree/master/homework/example)
--------

## 其他
其他細節請前往:

* [W3School](https://www.w3schools.com/css/default.asp)
* [菜鸟教程](https://www.runoob.com/css/css-tutorial.html)