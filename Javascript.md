# 簡介
**JavaScript**(通常縮寫為**JS**)是一種進階的、直譯的程式語言。JavaScript是一門基於原型、頭等函式的語言，是一門多範式的語言，它支援物件導向程式設計，指令式編程，以及函式語言程式設計。它提供語法來操控文字、陣列、日期、以及[正規表達式](https://zh.wikipedia.org/zh-tw/%E6%AD%A3%E5%88%99%E8%A1%A8%E8%BE%BE%E5%BC%8F)等，不支援輸入輸出，比如網路、儲存和圖形等，但這些都可以由它的宿主環境提供支援。它被世界上絕大多數網站所使用，也被世界主流瀏覽器(Chrome、IE、Firefox、Safari、Opera)支援。

JavaScript和Java在名字和語法上都有很多相似性，但這兩門程式語言從設計之初就有很大的不同，JavaScript的語言設計受到[Self](https://zh.wikipedia.org/zh-tw/Self)和[Scheme](https://zh.wikipedia.org/zh-tw/Scheme)的影響。在語法結構上它又與C語言有很多相似(例如if條件語句、switch語句、while迴圈、do-while迴圈等)。

# 範例
## for迴圈
#### 程式碼:
```
for(var i = 1; i<=10; i++){
    console.log(i)
}
```
#### 輸出:
```
1
2
3
4
5
6
7
8
9
10
```
## while迴圈
#### 程式碼:
```
i=0;
while(i<=10){
    console.log(i);
    i++;
}
```
#### 輸出:
```
1
2
3
4
5
6
7
8
9
10
```
## Function
### 階乘
#### 程式碼:
```
function f(n){
    var a = 1
    for(var i = 1;i<=n;i++){
        a*=i
    }
    return a
}
console.log('10! = '+f(10))
console.log('5! = '+f(5))
console.log('12! = '+f(12))
```
#### 輸出:
```
10! = 3628800
5! = 120
12! = 479001600
```
### 質數判斷
#### 程式碼:
```
function isPrime(n) {
    var c = 0
    for(var i = 1;i<=n;i++){
        if (n%i == 0) c += 1
    }
    if (c == 2) return 'true'
    else return 'false'
}
console.log('isPrime(17) => '+isPrime(17))
console.log('isPrime(15) => '+isPrime(15))
console.log('isPrime(100) => '+isPrime(100))
```
#### 輸出:
```
isPrime(17) => true
isPrime(15) => false
isPrime(100) => false
```
### 費波那契數列
#### 程式碼(費氏數列第七個數):
```
function f(n){
    if(n==0)return 0
    else if(n==1)return 1
    else return f(n-2)+f(n-1)
}
console.log(f(7))
```
#### 輸出:
```
13
```
## 物件導向
### 分數運算
#### 程式碼:
```
class Ratio {
    constructor(a, b){
        this.a = a;
        this.b = b;
    }
    add(c){
        return new Ratio(this.a*c.b+c.a*this.b,this.b*c.b)
    }
    mul(d){
        return new Ratio(this.a*d.b-d.a*this.b,this.b*d.b)
    }
    reduce(){
        var n;
        if (this.a/this.b >= 1) n = this.b;
        else n = this.a
        for (var i = 2;i<=n;i++){
            if (this.a%i==0 && this.b%i==0){
                this.a /= i;
                this.b /= i;
                n /= i;
                i = 1;
            }
        }
    }
    toString(){
        return this.a + '/' + this.b;
    }
}
var r1 = new Ratio(23,2);
var r2 = new Ratio(77,2);
var r3 = r2.mul(r1);
var r5 = r1.add(r2);
var r4 = new Ratio(128,1024);
r5.reduce();
r4.reduce();
console.log(r5.toString());
console.log(r4.toString());
```
```
r5 = (23/2 + 154/4)
r4 = 128/1024
r3 = (154/4 - 23/2)
約分(r5)
約分(r4)
約分(r3)
```
#### 輸出:
```
50/1
1/8
27/1
```
### 向量處理
#### 程式碼:
```
class Vector {
  constructor(array) {
    this.a = array
  }

  length() {
    var x =0;
    for(let i=0;i<this.a.length;i++){
      x += Math.pow(this.a[i],2);
    }
    return Math.sqrt(x);
  }

  neg() {
    var x = [];
    for(let i=0;i<this.a.length;i++){
      x[i]=-this.a[i];
    }
    return new Vector(x);
  }

  add(p2) {
    var x = [];
    for(let i=0;i<this.a.length;i++){
      x[i]=this.a[i]+p2.a[i];
    }
    return new Vector(x);
  }

  sub(p2) {
    return this.add(p2.neg());
  }

  dot(p2) {
    var x=0;
    for(let i=0;i<this.a.length;i++){
      x+=this.a[i]*p2.a[i];
    }
    return x;
  }

  distance(p2) {
    return this.sub(p2).length();
  }

  toString() {
    return this.a.toString();
  }
}
let p = new Vector([1,2,3]);
let p2 = new Vector([2,3,4]);
console.log(p);
console.log('p = ('+ p.toString()+')');
console.log('p.length = ', p.length());
console.log('p.neg = ('+ p.neg().toString()+')');
console.log('p.add(p2) = ('+ p.add(p2).toString()+')');
console.log('p.sub(p2)=('+ p.sub(p2)+')');
console.log('p.dot(p2)=', p.dot(p2));
console.log('p.sub(p2).length()=', p.sub(p2).length());
console.log('p.distance(p2)=', p.distance(p2));
```
#### 輸出:
```
Vector { a: [ 1, 2, 3 ] }
p = (1,2,3)
p.length =  3.7416573867739413
p.neg = (-1,-2,-3)
p.add(p2) = (3,5,7)
p.sub(p2)=(-1,-1,-1)
p.dot(p2)= 20
p.sub(p2).length()= 1.7320508075688772
p.distance(p2)= 1.7320508075688772
```
--------
### [範例原始碼](https://github.com/dallas145/wp110b/tree/master/homework/js)
--------
## 其他

### ` alert() `、` confirm() `、` prompt() `範例
```
function A(){
    alert("This is Alert.");
}
function B(){
    if(confirm("This is confirm")==true)alert("You agree.");
    else alert("You don't agree.");
}
function C(){
    var n=prompt("This is prompt, try to enter something.");
    if(n==""||n==null)alert("You entered nothing.");
    else alert("You entered: "+n);
}
```
[example](https://dallas145.github.io/wp110b/homework/example/ex5.html)

##

其他細節請前往:
* [W3School](https://www.w3schools.com/js/default.asp)
* [菜鸟教程](https://www.runoob.com/js/js-tutorial.html)