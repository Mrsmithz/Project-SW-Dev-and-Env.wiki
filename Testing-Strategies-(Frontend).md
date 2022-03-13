# Frontend

## Unit Test

เราได้มีการทำ Unit Test โดยอิงตาม Acceptance Test ในทุกๆข้อ เราจึงทำการ Test ในทุกๆ Condition ของการ Validate ต่างๆ ดังนี้
<ul>
  <li>การอัพโหลดไฟล์เอกสาร
     <ul>
      <li>Case อัพโหลดเอกสารเป็นไฟล์ PDF เพียงไฟล์เดียว</li>
      <li>Case อัพโหลดเอกสารเป็นไฟล์อื่นๆ ที่ไม่ใช่ PDF เพียงไฟล์เดียว</li>
      <li>Case อัพโหลดเอกสารเป็นไฟล์ PDF มากกว่า 1 ไฟล์</li>
      <li>Case อัพโหลดเอกสารเป็นไฟล์อื่นๆ ที่ไม่ใช่ PDF มากกว่า 1 ไฟล์</li>
    </ul>
  </li>
</ul>

<ul>
  <li>การตรวจสอบชื่อโพสต์
     <ul>
      <li>Case กรอกชื่อโพสต์ที่มีขนาดไม่น้อยกว่า 3 ตัวอักษร และไม่เกิน 40 ตัวอักษร</li>
      <li>Case กรอกชื่อโพสต์น้อยกว่า 3 ตัวอักษร</li>
      <li>Case กรอกชื่อโพสต์เกิน 40 ตัวอักษร</li>
    </ul>
  </li>
</ul>

<ul>
  <li>การอัพโหลดรูป Preview
     <ul>
      <li>Case อัพโหลดไฟล์เป็นไฟล์ .jpg</li>
      <li>Case อัพโหลดไฟล์เป็นไฟล์ .png</li>
      <li>Case อัพโหลดไฟล์เป็นไฟล์ .pdf</li>
      <li>Case อัพโหลดไฟล์เป็นไฟล์ .txt</li>
    </ul>
  </li>
</ul>

<ul>
  <li>การตรวจสอบชื่อแท๊ก (Tag)
     <ul>
      <li>Case กรอกชื่อแท๊กที่มีขนาดไม่น้อยกว่า 2 ตัวอักษร และไม่เกิน 15 ตัวอักษร</li>
      <li>Case กรอกชื่อแท๊กน้อยกว่า 2 ตัวอักษร</li>
      <li>Case กรอกชื่อแท๊กเกิน 15 ตัวอักษร</li>
    </ul>
  </li>
</ul>

## Coponents Test

เราได้มีการทำ Component Test เป็นการทดสอบ component หลักๆของ Create Post Feature ดังนี้

<ul>
  <li>ทดสอบว่าสามารถเรียก หน้า Create Post ได้อย่างถูกต้อง</li>
</ul>

## End-to-End Test

เราได้มีการทำ End-to-End Test เป็นการทดสอบ Create Post Feature ตั้งแต่ต้นจนจบ

<ul>
  <li>กดปุ่มสร้างโพสต์</li>
  <li>Upload pdf file</li>
  <li>กรอกฟอร์มทั้งหมด</li>
  <li>กดปุ่ม Finish</li>
</ul>

# Backend