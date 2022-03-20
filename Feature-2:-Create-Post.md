&emsp; Feature สำหรับการสร้างโพสต์ใหม่สำหรับการเก็บ Document โดยในโพสต์จะต้องใส่รายละเอียดของโพสต์ด้วย เช่น ชื่อโพสต์, ความอธิบาย, Tag, ไฟล์, ความเป็นส่วนตัวของโพสต์ (ถ้าหากตั้งเป็น Private จะสามารถใส่ผู้ที่สามารถดาวน์โหลดได้ด้วย)
# User Flow
<img src="https://i.imgur.com/jQIT4ZB.jpg" width="100%">
<br>
<br>


1. User ที่ทำการ Login แล้วทำการเข้าไปที่หน้า Home
2. User ทำการกดปุ่มสร้างโพสต์ที่มุมขวาล่างของจอ
3. เมื่อ User มาที่หน้าสร้างโพสต์แล้ว ขั้นตอนแรกคือการอัพโหลดไฟล์ เราจะสามารถอัพโหลดไฟล์ได้แค่อันเดียวเท่านั้น เมื่ออัพโหลดเสร็จ จะมีปุ่มให้กดไปหน้าถัดไป
4. ขั้นตอนต่อมาคือ User ต้องกรอกข้อมูลของโพสต์ที่จะสร้าง โดย User สามารถกดปุ่ม Auto Fill เพื่อให้ใส่ Title และ Tag ได้เลย
5. เมื่อกรอกเสร็จแล้ว ทำการกดปุ่ม Next ถ้า Validate รายเอียดที่กรอกไว้ผ่าน เว็บก็จะทำการเปลี่ยนหน้าไปหน้ายืนยันการสร้างโพสต์
6. เมื่อ User ตรวจสอบความถูกต้องเรียบร้อยแล้ว กดปุ่ม Finish เพื่อยืนยันการสร้างโพสต์ เว็บจะเปลี่ยนไปยังหน้าโพสต์ที่เราสร้าง

# UI Flow
### Home Page
<img src="https://i.imgur.com/ksX1ACc.jpg" width="50%">

### Create Post Page (Upload file)

<img src="https://i.imgur.com/Cnr0nz9.jpg" width="50%">

### Create Post Page (Fill form)

<img src="https://i.imgur.com/Vdfj3QV.jpg" width="50%">

### Create Post Page (Preview post)

<img src="https://i.imgur.com/KzgfgNV.jpg" width="50%">
<br>
<br>

# Acceptance Test
| Case No  | Case name | Case description | input: title | input: tagInput | input: previewImage | input : Files | Expected result |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| <p align="center">1</p> | Upload File Success | ทำการอัพโหลดไฟล์ PDF ขึ้นไป 1 ไฟล์ | - | - | - | tools_midterm.pdf | มีปุ่ม Next ขึ้นมาเพื่อที่จะกดไปหน้าต่อไป |
| <p align="center">2</p> | Upload File Fail | ทำการอัพโหลดไฟล์ PDF ขึ้นไปมากกว่า 1 ไฟล์ | - | - | - | tools_midterm.pdf, tools_midterm2.pdf | ขึ้นแจ้งเตือนว่าใส่ไฟล์มากเกินไป |
| <p align="center">3</p> | Upload File Fail | ทำการอัพโหลดไฟล์ชนิดอื่นที่ไม่ใช่ PDF | - | - | - | tools.png | ขึ้นแจ้งเตือนว่าใส่ไฟล์ผิดประเภท |
| <p align="center">4</p> | Fill Create Post Form Success | กรอกข้อมูล Title ที่มีขนาดไม่น้อยกว่า 3 ตัวอักษร และไม่เกิน 40 ตัวอักษร | Midterm Tools | - | - | tools_midterm.pdf | สามารถกดปุ่ม Next ได้ |
| <p align="center">5</p> | Fill Create Post Form Fail | กรอกข้อมูล Title น้อยกว่า 3 ตัวอักษร | Mi | - | - | tools_midterm.pdf | ขึ้นแจ้งเตือนว่า ให้ใส่ Title ไม่น้อยกว่า 3 ตัวอักษร |
| <p align="center">6</p> | Fill Create Post Form Fail | กรอกข้อมูล Title เกิน 40 ตัวอักษร | Miiiiiii... (มากกว่า 40 ตัวอักษร) | - | - | tools_midterm.pdf | ขึ้นแจ้งเตือนว่า ให้ใส่ Title ไม่เกิน 40 ตัวอักษร |
| <p align="center">7</p> | Upload Preview Image Success | ใส่ไฟล์ที่เป็น .png / .jpg ลงไป | - | - | preview.jpg | tools_midterm.pdf | มีรูปแสดงขึ้นมาให้เราเห็น |
| <p align="center">8</p> | Upload Preview Image Fail | ใส่ไฟล์ที่ไม่ใช่ .png / .jpg ลงไป | - | - | preview.js | tools_midterm.pdf | ไม่มีอะไรเกิดขึ้นกับรูป |
| <p align="center">9</p> | Add Tag Success | กรอกชื่อ Tag ที่ต้องการจะเพิ่มที่มีขนาดไม่น้อยกว่า 2 ตัวอักษร และไม่เกิน 15 ตัวอักษร | - | New | - | tools_midterm.pdf | สามารถกดปุ่ม Add ได้เพื่อที่จะเพิ่ม Tag ในโพสต์ |
| <p align="center">10</p> | Add Tag Fail | กรอกชื่อ Tag น้อยกว่า 2 ตัวอักษร | - | N | - | tools_midterm.pdf | ขึ้นแจ้งเตือนว่า ให้ใส่ชื่อ Tag ไม่น้อยกว่า 2 ตัวอักษร |
| <p align="center">11</p> | Add Tag Fail | กรอกชื่อ Tag เกิน 15 ตัวอักษร | - | Newww... (มากกว่า 15 ตัวอักษร) | - | tools_midterm.pdf | ขึ้นแจ้งเตือนว่า ให้ใส่ชื่อ Tag ไม่เกิน 15 ตัวอักษร |
# Technical
## Frontend
* Design UI

<img src="https://i.imgur.com/iPu77zd.jpg" width="70%">

* Develop

<img src="https://i.imgur.com/bAtCTba.jpg" width="70%">

* Test

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/2/test.png?raw=true" width="70%">

* Deploy

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/2/deploy.png?raw=true" width="70%">
<br>
<br>

## Backend
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/backend/2.png?raw=true" width="80%">
<br>
<br>

# Database
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/db/db.png" width="80%">
<br>
<br>