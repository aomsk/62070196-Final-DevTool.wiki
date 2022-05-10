# ขั้นตอนการ Build 
### ขั้นตอนการ Build ของ Frontend
ใช้คำสั่ง npm run build
ไฟล์ที่ Build ทั้งหมดจะอยู่ใน Folder dist
### ขั้นตอนการ Build ของ Backend
-
# ขั้นตอนการ Deploy
frontend และ Backend จะ Deploy ที่ Heroku โดยจะมีขั้นตอน ดังนี้
login account ของ Heroku
```
$ heroku login
```
clone repo ลงเครื่อง
```
$ heroku git:clone -a ชื่อ repo 
$ cd tasks-nodejs-mongodb
```
add ไฟล์ และ push ขึ้น Heroku
```
$ git add .
$ git commit -am "make it better"
$ git push heroku main
```