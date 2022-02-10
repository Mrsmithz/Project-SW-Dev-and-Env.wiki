# Github Working Process

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/flow/working_process.png?raw=true" width="90%">


1. สมาชิกในกลุ่มทำการ clone หรือ pull จาก Remote Repository มายัง Local Repository 
2. สมาชิกทำงานและแก้ไขภายใน Local Repository ของตัวเอง
3. ทำการแตก branch feature ตามที่ได้รับมอบหมาย
4. ทำการ push branch ที่แตกเข้า Remote Repository
5. เปิด pull request เพื่อ merge branch feature ที่แตกมากลับเข้า branch dev
6. ทำการรีวิว 2 คนขึ้นไปแล้วจึง merge

<br>
<br>

# Branch Strategy

<img src="https://github.com/Mrsmithz/Project-SW-Dev-and-Env/blob/main/src/assignment/flow/strategy2.png?raw=true" width="90%">


1. main : branch หลัก
2. dev: branch สำหรับทำการ develop และ test
3. feature: branch สำหรับแต่ละ feature
4. component: branch สำหรับสร้าง component

## การตั้งชื่อ Branch 
> นำชื่อที่ feature มาตั้งเป็นชื่อ เช่น "createpost"

<br>
<br>

# ข้อกำหนดการเปิด Pull request

:heavy_check_mark: &nbsp;feature > dev / dev > main
<br>
:heavy_check_mark: &nbsp;reviewer 1 คน
<br>
:heavy_check_mark: &nbsp;ระบุหัวข้อ title ให้เข้าใจง่าย
<br>
:heavy_check_mark: &nbsp;รับผิดชอบ feature ละคน หรือถ้าต้องการเปลี่ยนผู้รับผิดชอบต้องปรึกษาเพื่อนร่วมทีมด้วย
<br>
:heavy_check_mark: &nbsp;ผู้ที่จะเปิด pull request ของ branch ไหน ต้องเป็นผู้รับผิดชอบเกี่ยวกับ branch ด้วย
<br>
:x: &nbsp;ห้าม feature > main
<br>
:x: &nbsp;ห้ามปิด pull request โดยไม่บอกให้ผู้อื่นทราบ
<br>
:x: &nbsp;ห้าม merge ถ้า reviewer ยังไม่ได้ review 
<br>
