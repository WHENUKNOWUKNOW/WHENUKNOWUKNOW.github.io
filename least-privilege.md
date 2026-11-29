# Least Privilege (หลักการให้สิทธิ์น้อยที่สุด)

> 30 November — International Computer Security Day

---

## 🔑 Keyword

**Least Privilege** — หรือ *Principle of Least Privilege (PoLP)*, *Principle of Minimal Privilege*, *Principle of Least Authority (POLA)*

คำที่เกี่ยวข้อง: Need-to-Know, Separation of Duties, Privilege Creep, Role-Based Access Control (RBAC), Just-in-Time (JIT) Access, Zero Trust

---

## 📖 Definition

### 1. CISSP Glossary (ISC2)

> **Least Privilege** — The principle that users and programs should have only the minimum privileges necessary to complete their tasks.

ที่มา: ISC2 CISSP Glossary — <https://www.isc2.org/certifications/cissp/cissp-student-glossary>

### 2. Other Sources

**NIST (CSRC Glossary, อ้างอิง NIST SP 800-53 Rev. 5 / CNSSI 4009)**

> The principle that a security architecture is designed so that each entity is granted the minimum system resources and authorizations that the entity needs to perform its function.

ที่มา: <https://csrc.nist.gov/glossary/term/least_privilege>

**Saltzer & Schroeder (1975), *The Protection of Information in Computer Systems***

> Every program and every user of the system should operate using the least set of privileges necessary to complete the job.

ที่มา: J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, vol. 63, no. 9, 1975 — บทความต้นฉบับที่วางหลักการนี้เป็นหนึ่งใน 8 หลักการออกแบบระบบที่ปลอดภัย

### 3. Thai Definition by 2 GenAI

**GenAI #1 — Claude (Anthropic)**

> **หลักการให้สิทธิ์น้อยที่สุด** คือหลักการที่กำหนดว่าผู้ใช้ โปรแกรม หรือกระบวนการใด ๆ ในระบบ ควรได้รับสิทธิ์การเข้าถึงเพียงเท่าที่จำเป็นต่อการปฏิบัติงานของตนเท่านั้น และเป็นระยะเวลาเท่าที่จำเป็นเท่านั้น เพื่อจำกัดความเสียหายที่อาจเกิดขึ้นหากบัญชีหรือโปรแกรมนั้นถูกโจมตี ใช้งานผิดพลาด หรือถูกนำไปใช้ในทางที่ผิด

**GenAI #2 — (ChatGPT)**

> **Least Privilege** (หลักการให้สิทธิ์เท่าที่จำเป็น) คือ หลักการด้านความปลอดภัยคอมพิวเตอร์ที่กำหนดให้ผู้ใช้หรือระบบได้รับสิทธิ์เข้าถึงข้อมูลและทรัพยากรเฉพาะที่จำเป็นต่อการทำงานเท่านั้น ไม่ให้สิทธิ์เกินความจำเป็น เพื่อลดความเสี่ยงจากการเข้าถึงข้อมูลโดยไม่ได้รับอนุญาตและจำกัดความเสียหายหากเกิดการโจมตีทางไซเบอร์

---

## 💡 Examples

### ตัวอย่างในชีวิตประจำวัน
- **พนักงานรักษาความปลอดภัยในโรงแรม** ได้คีย์การ์ดที่เปิดได้เฉพาะประตูทางเดินและห้องเครื่อง แต่เปิดห้องพักแขกไม่ได้
- **แม่บ้านทำความสะอาด** ได้กุญแจเฉพาะชั้นที่รับผิดชอบในวันนั้น ไม่ใช่กุญแจผีที่เปิดได้ทุกห้อง

### ตัวอย่างด้านระบบปฏิบัติการ
- ใช้งานคอมพิวเตอร์ประจำวันด้วย **บัญชีผู้ใช้ทั่วไป (Standard User)** แทนบัญชี Administrator และยืนยันสิทธิ์ผ่าน UAC เฉพาะตอนติดตั้งโปรแกรม
- บน Linux ใช้ `sudo` เฉพาะคำสั่งที่ต้องการสิทธิ์ root แทนการ login เป็น root ตลอดเวลา และจำกัดใน `/etc/sudoers` ได้ว่าให้ใครรันคำสั่งอะไรได้บ้าง

```bash
# ให้ผู้ใช้ deploy รีสตาร์ทได้เฉพาะ nginx เท่านั้น
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart nginx
```

### ตัวอย่างด้านฐานข้อมูล
- แอปพลิเคชันที่แค่อ่านรายงาน ควรใช้ database user ที่มีแค่สิทธิ์ `SELECT` ไม่ใช่ user ที่ `DROP TABLE` ได้

```sql
CREATE USER report_app WITH PASSWORD '...';
GRANT SELECT ON sales, customers TO report_app;   -- อ่านได้อย่างเดียว เฉพาะ 2 ตาราง
```

### ตัวอย่างด้าน Cloud (AWS IAM)
- ให้ Lambda function อ่านไฟล์ได้เฉพาะ bucket ที่ต้องใช้ แทนการให้ `s3:*` บนทุก resource

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-app-uploads/*"
}
```

### ตัวอย่างด้าน Container / Application
- รัน Docker container ด้วย user ที่ไม่ใช่ root (`USER appuser` ใน Dockerfile)
- แอปบนมือถือขอสิทธิ์เข้าถึงกล้องหรือตำแหน่งเฉพาะตอนที่ใช้ฟีเจอร์นั้น ("Allow only while using the app")
- GitHub Personal Access Token แบบ fine-grained ที่ให้สิทธิ์เฉพาะ repo เดียว และอ่านอย่างเดียว

### ตัวอย่างเหตุการณ์จริงเมื่อไม่ทำตามหลักการ
- **Capital One Data Breach (2019)** — ผู้โจมตีใช้ช่องโหว่ SSRF ใน Web Application Firewall เพื่อขโมย credential ของ IAM role ที่ผูกกับเครื่องนั้น เนื่องจาก role ดังกล่าวมีสิทธิ์อ่าน S3 bucket กว้างเกินกว่าที่ WAF จำเป็นต้องใช้ ทำให้ข้อมูลลูกค้ากว่า 100 ล้านรายรั่วไหล หากจำกัดสิทธิ์ role ตามหลัก Least Privilege ความเสียหายจะถูกจำกัดลงอย่างมาก

---

## 🧩 ทำไมถึงสำคัญ

| ประโยชน์ | คำอธิบาย |
|---|---|
| ลดพื้นที่การโจมตี (Attack Surface) | บัญชีที่ถูกเจาะได้ก็ทำอะไรได้น้อย |
| จำกัดความเสียหาย (Limit Blast Radius) | มัลแวร์หรือผู้โจมตีลุกลามไปส่วนอื่นได้ยาก (ลด Lateral Movement) |
| ลดความผิดพลาดจากคน | ผู้ใช้ไม่สามารถลบหรือแก้ไขสิ่งที่ไม่เกี่ยวข้องโดยไม่ตั้งใจ |
| ช่วยเรื่อง Compliance | สอดคล้องกับมาตรฐานเช่น ISO 27001, PCI DSS, NIST SP 800-53 (AC-6) |

**ข้อควรระวัง — Privilege Creep:** เมื่อพนักงานย้ายตำแหน่งแล้วได้สิทธิ์ใหม่เพิ่มแต่สิทธิ์เก่าไม่ถูกถอน สิทธิ์จะสะสมจนเกินความจำเป็น จึงควรทำ **Access Review** เป็นระยะ

---

## 📚 References

1. ISC2. *CISSP Glossary.* <https://www.isc2.org/certifications/cissp/cissp-student-glossary>
2. NIST CSRC. *Glossary: least privilege.* <https://csrc.nist.gov/glossary/term/least_privilege>
3. NIST SP 800-53 Rev. 5, Control AC-6 *Least Privilege.* <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
4. Saltzer, J. H., & Schroeder, M. D. (1975). *The Protection of Information in Computer Systems.* Proceedings of the IEEE, 63(9), 1278–1308.
5. AWS. *Security best practices in IAM — Apply least-privilege permissions.* <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html>
