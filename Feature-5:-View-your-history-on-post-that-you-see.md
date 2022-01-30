Feature นี้มีไว้เพื่อให้ User สามารถดูได้ว่าในอดีตเคยตนเองดูโพสต์อะไรบ้าง 10 อันดับจากที่ดูล่าสุดที่หน้า Home เพื่อที่ช่วยให้ User สามารถหาโพสต์ที่เคยดูง่ายขึ้น

# User Flow
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/flow/user_flow_5.png?raw=true" width="100%">
<br>
<br>

1. User ที่ทำการ Login แล้วทำการเข้าไปที่หน้า Home
2. User ทำการค้นหาและเลือก Post ที่ต้องการ แล้วคลิกเข้าไปใน Post
3. User กดกลับไปที่หน้าหลัก (Home)
4. User จะสามารถเห็นรายชื่อโพสต์ที่เคยดูล่าสุด  10 อันดับจากที่ดูล่าสุดแล้วสามารถกดเข้าไปดูใหม่ได้

# UI Flow
<br>

### Homepage

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/Home.png?raw=true" width="90%">

### Post Detail Page

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/uiflow/PostDetail.png?raw=true" width="90%">
<br>
<br>

# Acceptance Test
| Case No  | Case name | Case description | Input | Expected result |
| :---: | ------------- | ------------- | :---:  | ------------- |
1 | กดเข้า Post ที่เคยดูไว้สำเร็จ | กดเข้าดู Post ที่เคยดูไว้ในหน้า Home แล้วแสดงผลปกติ | - | แสดงผลหน้า Post ตามปกติ
2 | กดเข้า Post ที่เคยดูไว้ไม่สำเร็จ | กดเข้าดู Post ที่เคยดูไว้ในหน้า Home แต่ Post นั้นถูกลบโดยเจ้าของ | - | แสดงผลหน้าแจ้งเตือนว่าไม่มี Post นี้อยู่
3 | กดเข้า Post ที่เคยดูไว้ไม่สำเร็จ | กดเข้าดู Post ที่เคยดูไว้ในหน้า Home แต่ Post นั้นถูกเจ้าของตั้งค่าความเป็นส่วนตัวเป็น Only me | - | แสดงผลหน้าแจ้งเตือน Post นี้ไม่สามารถเข้าชมได้
# Technical
## Frontend
* Design UI

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/5/design.png?raw=true" width="90%">

* Develop

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/5/develop.png?raw=true" width="90%">

* Test

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/5/test.png?raw=true" width="90%">

* Deploy

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/frontend/5/deploy.png?raw=true" width="90%">
<br>
<br>

## Backend
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/flow/backend_flow3.png?raw=true" width="80%">
<br>
<br>

# Database
<br>
<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/flow/db_flow.png?raw=true" width="50%">
<br>
<br>