# 簡介
**超文本標記語言**(**H**yper**T**ext **M**arkup **L**anguage 簡稱: **HTML**)是一種建立於網頁的標準標記語言。
HTML是一種基礎技術，常與CSS、JavaScript一起被眾多網站用於設計網頁、網頁應用程式及行動裝置應用程式的使用者介面。
網頁瀏覽器可以讀取HTML檔案，並將其彩現為視覺化網頁。HTML描述了一個網站的結構語意隨著線索的呈現，使之成為一種標記語言而非程式語言。

HTML元素是建構網站的基石。HTML允許嵌入圖像與物件，並且可以用於建立互動式表單，他被用來結構化資訊————例如標題、段落和列表等等，也可以用來在一定程度上描述文件的外觀和語意。HTML的語言形式為尖括號包圍的HTML元素(如` <html> `)，瀏覽器使用HTML標籤和指令碼來詮釋網頁內容，但不會將他們顯示在頁面上。

HTML可以嵌入如**JavaScript**的手稿語言，他們會影響HTML網頁的行為。網頁瀏覽器也可以參照**階層式樣式表**(CSS)來定義文字和其他元素的外觀與布局。

# 標記
## 範例:
```
<!DOCTYPE html>
<html>
<head>
<title>網頁標題</title>
</head>
<body>

<h1>標題<h1>
<p>文字</p>

</body>
</html>
```
標籤通常是成對的，如` <h1> `和` </h1> `。成對的標籤中，第一個是開始標籤，第二個是結束標籤。兩個標籤之間為元素的內容，有些標籤沒有內容，為空元素，如` <img> `。

### 標題
HTML標題由` <h1> `到` <h6> `六個標籤構成，字型由大到小遞減:
```
<h1>一級標題</h1>
<h2>二級標題</h2>
<h3>三級標題</h3>
<h4>四級標題</h4>
<h5>五級標題</h5>
<h6>六級標題</h6>
```
<h1>一級標題</h1>
<h2>二級標題</h2>
<h3>三級標題</h3>
<h4>四級標題</h4>
<h5>五級標題</h5>
<h6>六級標題</h6>

##
### 段落
```
<p>第一段</p> <p>第二段</p>
```
<p>第一段</p> <p>第二段</p>

##
### 換行
```
<p>用<br>來進行<br>換行</p>
```
<p>用<br>來進行<br>換行</p>

##
### 連結
```
<a href="https://github.com/dallas145/wp110b/wiki/HTML">這個頁面的連結</a>
```
<a href="https://github.com/dallas145/wp110b/wiki/HTML">這個頁面的連結</a>

##
### 注釋
```
<!-- 這是注釋 -->
```
<!-- 這是注釋 -->
不會在網頁顯示。

##
### 圖片
```
<img src="https://upload.wikimedia.org/wikipedia/commons/8/84/HTML.svg" alt="圖片">
```
<img src="https://upload.wikimedia.org/wikipedia/commons/8/84/HTML.svg" alt="圖片">

## 其他
其他細節請前往:

* [W3School](https://www.w3schools.com/html/default.asp)
* [菜鸟教程](https://www.runoob.com/html/html-tutorial.html)