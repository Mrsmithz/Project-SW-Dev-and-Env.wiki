&emsp; Feature สำหรับการสร้างโพสต์ใหม่สำหรับการเก็บ Document โดยในโพสต์จะต้องใส่รายละเอียดของโพสต์ด้วย เช่น ชื่อโพสต์, ความอธิบาย, Tag, ไฟล์, ความเป็นส่วนตัวของโพสต์ (ถ้าหากตั้งเป็น Private จะสามารถใส่ผู้ที่สามารถดาวน์โหลดได้ด้วย)
# User Flow
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/flow/user_flow_2.jpg?raw=true" width="100%">
<br>
<br>

1. User ที่ทำการ Login แล้วทำการเข้าไปที่หน้า Home
2. User ทำการกดปุ่มสร้างโพสต์ที่มุมขวาล่างของจอ
3. เมื่อ User มาที่หน้าสร้างโพสต์แล้ว ขั้นตอนแรกคือการอัพโหลดไฟล์ เราจะสามารถอัพโหลดไฟล์ได้แค่อันเดียวเท่านั้น เมื่ออัพโหลดเสร็จ จะมีปุ่มให้กดไปหน้าถัดไป
4. ขั้นตอนต่อมาคือ User ต้องกรอกข้อมูลของโพสต์ที่จะสร้าง โดย User สามารถกดปุ่ม Auto Fill เพื่อให้ใส่ Title และ Tag ได้เลย
5. เมื่อกรอกเสร็จแล้ว ทำการกดปุ่ม Next ถ้า Validate รายเอียดที่กรอกไว้ผ่าน เว็บก็จะทำการเปลี่ยนหน้าไปหน้ายืนยันการสร้างโพสต์
6. เมื่อ User ตรวจสอบความถูกต้องเรียบร้อยแล้ว กดปุ่ม Finish เพื่อยืนยันการสร้างโพสต์ เว็บจะเปลี่ยนไปยังหน้าโพสต์ที่เราสร้าง

# UI Flow
<br>

### Home Page
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/Home.png?raw=true" width="90%">

### Create Post Page

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/CreatePost.png?raw=true" width="90%">

### Post Detail Page

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/PostDetail.png?raw=true" width="90%">
<br>
<br>

# Acceptance Test
| Case No  | Case name | Case description | input: title ( string length <= 20 ) | input : Description ( string length <= 30 ) | input : Tags (array length <= 10) | input : Files | input : Permission(public, private, only me) | Expected result |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| <p align="center">1</p> | Create Post Success | Create Post Success | <p align="center">SOP Lecture</p> | <p align="center">Lecture for SOP</p> | <p align="center">SOP</p> | sop_midterm.pdf, sop_final.pdf | <p align="center">public</p> | แสดงผลว่า สร้างโพสต์สำเร็จ|
| <p align="center">2</p> | Create Post Fail | Duplicate title  | <p align="center">SOP Lecture</p> |  <p align="center">Lecture for SOP</p> | <p align="center">SOP</p>| sop_midterm.pdf, sop_final.pdf | <p align="center">public</p> | แจ้งเตือนว่าชื่อโพสต์ซ้ำ |
| <p align="center">3</p> | Create Post Fail | ไม่กรอกชื่อโพสต์ |  |  <p align="center">Lecture for SOP</p> | <p align="center">SOP</p>| sop_midterm.pdf, sop_final.pdf | <p align="center">public</p> | แจ้งเตือนว่าไม่กรอกชื่อโพสต์ |
| <p align="center">4</p> | Create Post Fail | ไม่มีไฟล์อัพโหลด  | <p align="center">SOP Lecture</p> |  <p align="center">Lecture for SOP</p> | <p align="center">SOP</p>|  | <p align="center">public</p> | แจ้งเตือนว่าไม่อัพโหลดไฟล์ |
| <p align="center">5</p> | Create Post Fail | ไม่กรอก Permission  | <p align="center">SOP Lecture</p> |  <p align="center">Lecture for SOP</p> | <p align="center">SOP</p>| sop_midterm.pdf, sop_final.pdf | | แจ้งเตือนว่าไม่กรอก Permission |
| <p align="center">6</p> | Create Post Fail | ไม่กรอกชื่อโพสต์และไม่อัพโหลดไฟล์  | |  <p align="center">Lecture for SOP</p> | <p align="center">SOP</p> |  | <p align="center">public</p> | แจ้งเตือนว่าไม่กรอกชื่อโพสต์และไม่อัพโหลดไฟล์ |
| <p align="center">7</p> | Create Post Fail | ไม่กรอกชื่อโพสต์และไม่กรอก Permission  | |  <p align="center">Lecture for SOP</p> | <p align="center">SOP</p>| sop_midterm.pdf, sop_final.pdf | | แจ้งเตือนว่าไม่กรอกชื่อโพสต์และ Permission |
| <p align="center">8</p> | Create Post Fail | ไม่กรอกอัพโหลดไฟล์และไม่กรอก Permission | <p align="center">SOP Lecture</p> |  <p align="center">Lecture for SOP</p> | <p align="center">SOP</p> | | | แจ้งเตือนว่าไม่อัพโหลดไฟล์และไม่กรอก Permission |
| <p align="center">9</p> | Create Post Fail | ไม่กรอกชื่อโพสต์, ไม่กรอก Permissionและไม่อัพโหลดไฟล์  | | <p align="center">Lecture for SOP</p> | <p align="center">SOP</p>|  | | แจ้งเตือนว่าไม่กรอกชื่อโพสต์, Permissionและไม่อัพโหลดไฟล์ |
| <p align="center">10</p> | Create Post Fail | กรอกชื่อโพสต์ยาวเกิน 30 ตัวอักษร  | <p align="center">SOPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPP</p> | <p align="center">Lecture for SOP</p> | <p align="center">SOP</p>| sop_midterm.pdf, sop_final.pdf | <p align="center">public</p> | แจ้งเตือนว่าไม่กรอกชื่อโพสต์, Permissionและไม่อัพโหลดไฟล์ |
| <p align="center">11</p> | Create Post Fail | แจ้งเตือนว่ากรอกชื่อโพสต์เกิน 30 ตัวอักษร  | <p align="center">SOP Lecture</p> | ThisisOverFlowDescription11111111111111111<br>1111111111111111111111111111111111111111<br>1111111111111111111111111111111111111111<br>1111111111111111111111111111111111111111<br>11111111111111111111111111 | <p align="center">SOP</p> | sop_midterm.pdf, sop_final.pdf | <p align="center">public</p> | แจ้งเตือนว่ากรอกคำอธิบายเกิน 50 ตัวอักษร |
| <p align="center">12</p> | Create Post Fail | ใส่แท็กเกิน 10 ตัว  | <p align="center">SOP Lecture</p> | <p align="center">Lecture for SOP</p> | SOP1,SOP2, SOP3,SOP4, SOP5,SOP6, SOP7,SOP8, SOP9,SOP10, SOP11 | sop_midterm.pdf, sop_final.pdf | <p align="center">public</p> | แจ้งเตือนว่ามีแท็กมากกว่า 10 ตัว |
# Technical
## Frontend
* Design UI

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/2/design.png?raw=true" width="90%">

* Develop

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/2/develop.png?raw=true" width="90%">

* Test

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/2/test.png?raw=true" width="90%">

* Deploy

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/2/deploy.png?raw=true" width="90%">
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