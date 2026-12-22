# Week 3 — Flutter UI Debug Report

**116710905009-2:**  
**[Repository URL](https://github.com/KittisakSudsanguan/flutter-week3-debugging-116710905009-2):**  
**AI assistance used?** Yes i used gemini ในการช่วยตรวจสอบข้อผิดพลาด

> Save this file as `DEBUG_REPORT.md` in your public repository.

## Challenge 1 – Profile
**Visible problem(s):** พื้นหลังเป็นสีเหลืองสว่างจนแสบตาหัวข้อ AppBar ไม่ได้จัดกึ่งกลาง และปุ่มกดมีสีที่อ่านยาก
**Widget/property changed:** เปลี่ยน `Scaffold.backgroundColor` เป็นสีขาว/เทาอ่อน, ตั้งค่า `AppBar` ให้ `centerTitle: true` พร้อมปรับสีพื้นหลังและตัวอักษรให้อ่านง่าย, เพิ่ม `Padding`
**Reason the fix works:** การจัดระยะช่องว่าง ลำดับความสำคัญของขนาดตัวอักษร และคุมโทนสีให้เป็นไปในทิศทางเดียวกัน
**Before screenshot:** `screenshots/challenge1_before.png`
**After screenshot:** `screenshots/challenge1_after.png`

## Challenge 2 – Courses
**Visible problem(s):** รายการวิชาทั้ง 3 รายการลอยเป็นไอคอนกับข้อความแยกกันไม่ได้จัดไอคอน 1 อันที่สีไม่เหมือนอันอื่น 
**Widget/property changed:** จัดหัวข้อ Enrolled Courses ชิดซ้าย ใส่ `Padding` รอบนอกและเว้นระยะห่างหลังหัวข้อด้วย `SizedBox` 20–24 px,
**Reason the fix works:** การใช้ `Container` จัดกลุ่มแต่ละวิชาเป็นการ์ดที่มีสไตล์เดียวกันควบคู่กับ `Expanded` ช่วยให้หน้าจอสมดุลไม่เกิดปัญหา
**Before screenshot:** `screenshots/challenge2_before.png`
**After screenshot:** `screenshots/challenge2_after.png`

## Challenge 3 – Schedule
**Visible problem(s):** สไตล์ของรายการตารางเรียนไม่เท่ากันขนาดและสีของไอคอนนาฬิกาไม่เหมือนกัน
**Widget/property changed:** จัดหัวข้อชิดซ้ายขนาด 22 px , เพิ่ม `Padding` รอบนอก 20 px และเว้นระยะห่างแนวตั้ง 16–20 px, ปรับรายการตารางเรียนทั้งสองอันให้เป็นการ์ด `Container` ขอบมนสไตล์เดียวกัน, ปรับขนาดและสีของไอคอนนาฬิกา (`Icon`) ให้เท่ากัน, ครอบ `Text` ของชื่อวิชาที่ยาวด้วย `Expanded` พร้อมกำหนด `maxLines` และ `TextOverflow.ellipsis` และปรับ `TextStyle` ของเวลาและข้อความวันอังคารให้อ่านง่าย
**Reason the fix works:** `Expanded` ช่วยจำกัดพื้นที่ความกว้างของข้อความภายใน `Row` ทำให้ `maxLines` และ `TextOverflow.ellipsis` สามารถตัดคำ
**Before screenshot:** `screenshots/challenge3_before.png`
**After screenshot:** `screenshots/challenge3_after.png`
**Narrow-screen evidence:** `screenshots/challenge3_narrow.png`

## Challenge 4 – Dashboard
**Visible problem(s):** พื้นหลังสีเขียวเข้มรบกวนสายตาหัวข้อ AppBar ไม่ได้อยู่กึ่งกลางเมนูบริการทั้ง 4 อันยังไม่ได้ครอบเป็นการ์ด มีไอคอน 1 อันสีไม่เข้าพวกกล่องประกาศอ่านยาก และปุ่มกดทั้ง 2 ปุ่มมีสไตล์ไม่ตรงกัน
**Widget/property changed:** เปลี่ยน `Scaffold.backgroundColor` จากสีเขียวเป็นสีขาวหรือฟ้าอ่อน, จัดหัวข้อ `AppBar` กึ่งกลางและคุมโทนสีหลักให้เหมือนกัน, ปรับข้อความต้อนรับเป็น 22 px ตัวหนา และข้อความรอง 14–16 px, เพิ่ม `Padding` รอบนอก 20 px พร้อมระยะห่างแต่ละส่วนที่สม่ำเสมอ, ครอบเมนูบริการทั้ง 4 รายการด้วย `Container` ขอบมนสไตล์เดียวกัน, แก้สี `Icon` ที่เพี้ยนและตั้งขนาดเป็น 28–32 px พร้อมป้ายชื่อขนาด 12–14 px, ปรับกล่องประกาศให้เป็นการ์ดที่อ่านง่าย 
**Reason the fix works:** การเปลี่ยนพื้นหลังให้สบายตาและจัดกลุ่มเมนูบริการกับกล่องประกาศเป็นการ์ดที่คุมโทนเดียวกัน 
**Before screenshot:** `screenshots/challenge4_before.png`
**After screenshot:** `screenshots/challenge4_after.png`

## Reflection
1. Which error was hardest to recognize and why?
ปัญหาข้อความล้นขอบสังเกตยาก

2. What did you learn about Row, Column, and Container?
ได้เรียนรู้ว่า `Column` และ `Row` ใช้ควบคุมการจัดเรียงและระยะห่างในแนวตั้งและแนวนอนโดย `Row` ที่ข้อความยาวควรใช้ `Expanded` 

3. What would you improve if you had another 30 minutes?
หากมีเวลาเพิ่ม 30 นาที จะแยกโค้ดส่วนการ์ดที่ใช้งานซ้ำกันออกมาสร้างเป็น Customเพื่อลดโค้ดซ้ำซ้อน