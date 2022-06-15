# 安裝
## 下載
[Git-scm](https://git-scm.com/downloads)
## 設定SSH-Key
[Github setting](https://github.com/settings/keys)

點` New SSH key `

設定一個Title

到Visual Studo Code終端機輸入:
```
ssh-keygen
```
把取得的ssh-key的路徑複製，

若使用` PowerShell `，輸入:
```
type 路徑
```
若使用` Bash `，輸入:
```
cat 路徑
```
把那一長串複製下來，

再回到github，把它貼在Key的格子裡。

按` Add SSH Key `，新增SSH Key。

## Clone專案到自己電腦
到自己fork的專案，點` Code `，選SSH，複製:
```
git@github.com:xxxxx/wp110b.git
```
再到Visual Studio Code的終端機(` PowerShell `or` Bash `)，` cd `到喜歡的資料夾路徑，輸入:
```
git clone git@github.com:xxxxx/wp110b.git
```
專案就成功下載到電腦了。

## 指令
### 登入
```
git config --global user.email mikelg512@gmail.com
git config --global user.name dallas145
```
記得用申請github的email和github的username。
### 上傳
```
git add -A
git commit -m "內容"
git push origin master
```
### 下載
```
git pull origin master
```
