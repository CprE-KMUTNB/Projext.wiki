Preparation for the Project Development

Source Code Control:

: Github

Cloud for App Deployment:

: Heroku

Software Tools and Library:

: MongoDB

Development Framework:

: Express.js

MongoDB:
MongoDB เป็น open-source document database โดยเป็น
ฐานข้อมูล แบบ NoSQL คือ ไม่มี relation (ความสัมพันธ์)ของตารางแบบ
SQL ทั่วๆไป แต่ะเก็บ
ข้อมูลเป็นแบบ JSON (JavaScript Object
Notation) แทน การบันทึกข้อมูล ทุกๆ record ใน MongoDB

![1](https://user-images.githubusercontent.com/109776901/184200050-d2bcd682-d31a-4ad4-9937-f3e43d5099dc.jpg)

ภาพการติดตั้ง MongoDB

![2](https://user-images.githubusercontent.com/109776901/184201840-aa4f5758-8507-424b-8204-ac75071fc01d.jpg)

ภาพการเพิ่มข้อมูลเข้าใน collection ใน db

![3](https://user-images.githubusercontent.com/109776901/184203056-b7bf9e17-2022-428b-bfd0-bce996c7784d.jpg)

ภาพการเพิ่มข้อมูลแบบเป็น Array

Heroku:

Heroku
การทํา เว็บแอปพลิเคชันในสภาพแวดล้อมจริง มีความจำเป็นต้อง
เช่า Server ซึ่งมีค่าใช้จ่ายสูงอีกทั้งต้องตั้งค่าเครื่อง
Server เอง ทําให้เกิดความเสียเวลา และอาจเกิดข้อผิด
พลาดที่แก้ไขได้ยากจึงนํา heroku มาใช้แก้ปํญหาตรงนี้

![4](https://user-images.githubusercontent.com/109776901/184205970-f013ae5c-cf73-4de7-952e-bdc165a04102.jpg)

ภาพ หน้า webpage Heroku

Express.js

Express.js เป็น Web Application Framework จะมาช่วยในการทำงานฝั่ง Server โดยไม่ต้องไปยุ่งกับภาษาอื่นนอกจาก Javascript สำหรับการ พัฒนา Express.js ในเว็บไซต์จะพูดถึงการใช้ Routing (การกำหนดเส้นทางของระบบ) และ Middleware (การรับส่งข้อมูลของระบบ) สามารถเขียนได้ในรูปแบบ MVC ส่วนการเชื่อมต่อกับฐานข้อมูลสามารถใช้ MongoDB หรือจะใช้ MySql ก็ได้

![Screenshot 2022-08-12 155636](https://user-images.githubusercontent.com/109776901/184322407-fea82726-68fb-4d2e-99a2-080905905ed7.png)

ภาพ webpage ของ express.js
