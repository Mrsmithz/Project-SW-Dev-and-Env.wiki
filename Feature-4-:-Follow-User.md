Feature นี้มีไว้เพื่อให้ User สามารถรับการแจ้งเตือน Notification จาก User คนอื่นเมื่อ User นั้นทำอะไรบ้างอย่างเช่น โพสต์ Document ใหม่ โดยจะมีการแสดงยอด Follow ในหน้า Profile ของ User นั้นด้วย

# User Flow
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/flow/user_flow_4.png?raw=true" width="100%">
<br>
<br>

1. User ที่ทำการ Login แล้วทำการเข้าไปที่หน้า Home
2. User ทำการค้นหาและเลือก Post ที่ต้องการจะเข้าไปโหลดไฟล์ แล้วคลิกเข้าไปใน Post
3. User ทำการคลิกไปที่ปุ่ม See User Profile
4. User ทำการกดปุ่ม Follow User เพื่อทำการรับการแจ้งเตือนเมื่อ User นั้นโพสต์ Document ใหม่ หรือกดปุ่ม Unfollow เพื่อทำการเลิกติดตาม

# UI Flow
<br>

### Home Page
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/Home.png?raw=true" width="90%">

### Post Detail Page

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/HomeWithDetail.png?raw=true" width="90%">

### User Profile
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/userprofile.png?raw=true" width="90%">

# Acceptance Test
| Case No  | Case name | Case description | Input | Expected result |
| :---: | ------------- | ------------- | :---:  | ------------- |
| 1  | ติดตาม  | กดปุ่ม Follow +  | กดปุ่ม | ปุ่มเปลี่ยนสัญลักษณ์เป็นยกเลิกการติดตามและมีแจ้งเตือนขึ้นมาว่าติดตามใคร |
| 2  | ยกเลิกการติดตาม  | กดปุ่ม Unfollow -  | กดปุ่ม | ปุ่มเปลี่ยนสัญลักษณ์เป็นติดตามและมีแจ้งเตือนขึ้นมาว่ายกเลิกติดตามใคร |

# Technical
## Frontend
* Design UI

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/4/design.png?raw=true" width="90%">

* Develop

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/4/develop.png?raw=true" width="90%">

* Test

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/4/test.png?raw=true" width="90%">

* Deploy

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/4/deploy.png?raw=true" width="90%">
<br>
<br>

## Backend
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/backend/4.png?raw=true" width="80%">
<br>
<br>

# Database
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/db/db.png" width="80%">
<br>
<br>