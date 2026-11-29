# Role-Based Access Control (RBAC)

## นิยามตาม [CISSP](https://trainingcamp.com/glossary/role-based-access-control/)

- A method of restricting network access based on the roles of individual users within an organization, assigning permissions to roles rather than to individual users.

## นิยามตาม [NIST Glossary](https://csrc.nist.gov/glossary/term/role_based_access_control)

- A model for controlling access to resources where permitted actions on resources are identified with roles rather than with individual subject identities.
- Access control based on user roles (i.e., a collection of access authorizations a user receives based on an explicit or implicit assumption of a given role). Role permissions may be inherited through a role hierarchy and typically reflect the permissions needed to perform defined functions within an organization. A given role may apply to a single individual or to several individuals.

---

## แปลไทย

Gemini

- การควบคุมการเข้าถึงตามบทบาท การกำหนดสิทธิ์เข้าถึงระบบหรือข้อมูลโดยอิงจาก "บทบาท" ของผู้ใช้ (เช่น แอดมิน ผู้จัดการ พนักงาน)
- ระบบกำหนดสิทธิ์ตามตำแหน่งหรือหน้าที่ เหมาะกับบริบทงานองค์กรหรือธุรกิจที่เน้นความรับผิดชอบของแต่ละคนในทีม เช่น ฝ่ายบัญชีดูงบได้ แต่ฝ่ายขายดูได้เฉพาะข้อมูลลูกค้า
- การจัดการสิทธิ์ผู้ใช้ตามกลุ่มบทบาท เน้นมุมมองการดูแลระบบ (Admin) เวลาจัดการผู้ใช้จำนวนมาก จะผูกสิทธิ์ไว้กับบทบาทแล้วจับคนใส่บทบาทนั้น แทนที่จะแจกสิทธิ์รายบุคคลทีละคน

Claude

- วิธีการจำกัดการเข้าถึงเครือข่ายตามบทบาทของผู้ใช้แต่ละคนในองค์กร โดยกำหนดสิทธิ์ให้กับบทบาท แทนที่จะกำหนดให้กับผู้ใช้เป็นรายบุคคล
- โมเดลการควบคุมการเข้าถึงทรัพยากร ที่กำหนดว่าทำอะไรกับทรัพยากรได้บ้างตามบทบาท ไม่ได้กำหนดตามตัวตนของผู้ใช้แต่ละคน
- การควบคุมการเข้าถึงตามบทบาทของผู้ใช้ คือผู้ใช้จะได้รับชุดสิทธิ์เมื่อได้รับบทบาทนั้น ไม่ว่าจะได้รับโดยตรงหรือโดยนัย สิทธิ์ของบทบาทสืบทอดกันได้ตามลำดับชั้นของบทบาท และมักตรงกับสิทธิ์ที่จำเป็นต่อการทำงานตามหน้าที่ในองค์กร บทบาทหนึ่งใช้กับคนเดียวหรือหลายคนก็ได้

---

## ตัวอย่าง

- ระบบโรงพยาบาล: บทบาท "แพทย์" ดูและแก้ไขประวัติการรักษาได้ ส่วนบทบาท "เจ้าหน้าที่การเงิน" ดูได้เฉพาะข้อมูลค่าใช้จ่าย ไม่เห็นผลการวินิจฉัย
- ระบบบริษัท: พนักงานใหม่ฝ่ายบัญชีได้รับบทบาท "Accounting" ก็เข้าถึงระบบบัญชีได้ทันที และเมื่อย้ายแผนกหรือลาออก แค่ถอดบทบาทออก สิทธิ์ทั้งหมดก็หายไป ไม่มีสิทธิ์ค้างในระบบ

---
