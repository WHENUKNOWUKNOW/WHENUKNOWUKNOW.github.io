# Intrusion Prevention System (IPS) (ระบบป้องกันการบุกรุก)

> 30 November — International Computer Security Day

---

## 🔑 Keyword

**Intrusion Prevention System (IPS)** — หรือ *Intrusion Detection and Prevention System (IDPS)*, *Network-based IPS (NIPS)*, *Host-based IPS (HIPS)*

คำที่เกี่ยวข้อง: Intrusion Detection System (IDS – ระบบตรวจจับการบุกรุก), Signature-based Detection (การตรวจจับจากลายเซ็นการโจมตี), Anomaly-based Detection (การตรวจจับจากพฤติกรรมผิดปกติ), Inline Deployment (การติดตั้งขวางเส้นทางข้อมูล), False Positive / False Negative (แจ้งเตือนผิด / ตรวจไม่พบ), Next-Generation Firewall (NGFW – ไฟร์วอลล์ยุคใหม่), Defense in Depth (การป้องกันหลายชั้น)

---

## 📖 Definition

### 1. CISSP Glossary (ISC2)

> **Intrusion prevention system (IPS)** — A solution that monitors the environment and automatically takes action when it recognizes malicious attempts to gain unauthorized access.

**คำแปล:** ระบบป้องกันการบุกรุก (IPS) คือ โซลูชันที่คอยเฝ้าติดตามสภาพแวดล้อมของระบบ และดำเนินการตอบโต้โดยอัตโนมัติเมื่อตรวจพบความพยายามที่เป็นอันตรายในการเข้าถึงโดยไม่ได้รับอนุญาต

ที่มา: ISC2 CISSP Glossary — <https://www.isc2.org/certifications/cissp/cissp-student-glossary>

### 2. Other Sources

**NIST (CSRC Glossary, อ้างอิง NIST SP 800-82r3)**

> A system that can detect an intrusive activity and also attempt to stop the activity, ideally before it reaches its targets.

**คำแปล:** ระบบที่สามารถตรวจจับกิจกรรมการบุกรุก และพยายามหยุดยั้งกิจกรรมนั้นด้วย โดยหากเป็นไปได้ควรหยุดได้ก่อนที่การบุกรุกจะไปถึงเป้าหมาย

ที่มา: <https://csrc.nist.gov/glossary/term/intrusion_prevention_system>

**NISTIR 7711 (อ้างอิงใน CSRC Glossary)**

> System which can detect an intrusive activity and can also attempt to stop the activity, ideally before it reaches its targets.

**คำแปล:** ระบบที่สามารถตรวจจับกิจกรรมการบุกรุก และสามารถพยายามหยุดยั้งกิจกรรมนั้นได้ด้วย โดยหากเป็นไปได้ควรหยุดได้ก่อนที่จะไปถึงเป้าหมาย

ที่มา: NIST Interagency Report 7711 — <https://doi.org/10.6028/NIST.IR.7711>

### 3. Thai Definition by 2 GenAI

**GenAI #1 — Claude (Anthropic)**

> **ระบบป้องกันการบุกรุก** คือระบบรักษาความปลอดภัยที่ติดตั้งอยู่บนเส้นทางของข้อมูล (inline) คอยตรวจสอบทราฟฟิกเครือข่ายหรือกิจกรรมบนเครื่องแบบเรียลไทม์ เมื่อพบรูปแบบที่ตรงกับการโจมตีหรือพฤติกรรมผิดปกติ จะตอบสนองได้ทันทีโดยอัตโนมัติ เช่น ทิ้งแพ็กเก็ต ตัดการเชื่อมต่อ หรือบล็อก IP ต้นทาง เพื่อหยุดการโจมตีก่อนถึงเป้าหมาย ต่างจาก IDS ที่ทำได้เพียงตรวจจับและแจ้งเตือน

**GenAI #2 — (GrokBot)**

> **Intrusion Prevention System (IPS)** หรือระบบป้องกันการบุกรุก คือเทคโนโลยีด้านความปลอดภัยเครือข่ายที่ออกแบบมาเพื่อตรวจสอบ วิเคราะห์ และป้องกันภัยคุกคามทางไซเบอร์แบบเรียลไทม์ โดยระบบจะทำหน้าที่เฝ้าระวังทราฟฟิกที่ไหลผ่านเครือข่ายอย่างต่อเนื่อง และเมื่อตรวจพบกิจกรรมที่น่าสงสัยหรือเป็นอันตราย จะดำเนินการตอบสนองโดยอัตโนมัติทันที เช่น การบล็อกแพ็กเก็ตข้อมูล การตัดการเชื่อมต่อ การบล็อก IP Address ของผู้โจมตี หรือการส่งการแจ้งเตือนไปยังผู้ดูแลระบบ

---

## 💡 Examples

### ตัวอย่างในชีวิตประจำวัน
- **กล้องวงจรปิด (IDS) vs. พนักงานรักษาความปลอดภัยหน้าประตู (IPS)** — กล้องบันทึกและแจ้งเตือนได้ แต่ รปภ. ที่ยืนขวางทางเข้าสามารถห้ามคนที่น่าสงสัยไม่ให้เข้าอาคารได้ทันที
- **ระบบตรวจกระเป๋าที่สนามบิน** — ตรวจสัมภาระทุกชิ้นที่ผ่านเข้าไป หากพบของต้องห้ามก็ยึดไว้ ไม่ให้ผ่านเข้าเขตขึ้นเครื่อง

### ตัวอย่างด้านเครือข่าย (Network-based IPS)
- ติดตั้ง **Snort** หรือ **Suricata** ในโหมด inline ระหว่าง firewall กับเครือข่ายภายใน เพื่อทิ้งแพ็กเก็ตที่ตรงกับ signature การโจมตี

```bash
# Suricata/Snort rule: บล็อก IP ที่พยายามเชื่อมต่อ SSH เกิน 5 ครั้งใน 60 วินาที (brute force)
drop tcp any any -> $HOME_NET 22 (msg:"Possible SSH brute force"; flags:S; detection_filter:track by_src, count 5, seconds 60; sid:1000001; rev:1;)
```

### ตัวอย่างด้านเครื่องปลายทาง (Host-based IPS)
- ใช้ **Fail2ban** บน Linux อ่าน log แล้วสั่ง firewall แบน IP ที่ login ผิดซ้ำ ๆ โดยอัตโนมัติ

```ini
# /etc/fail2ban/jail.local
[sshd]
enabled  = true
maxretry = 5
findtime = 10m
bantime  = 1h
```

- ซอฟต์แวร์ Endpoint Protection (เช่น Microsoft Defender) ที่บล็อกโปรเซสซึ่งพยายามแก้ไขไฟล์ระบบหรือเข้ารหัสไฟล์จำนวนมากแบบ ransomware

### ตัวอย่างด้าน Cloud / Application
- **Next-Generation Firewall (NGFW)** เช่น Palo Alto, Fortinet ที่รวมฟังก์ชัน IPS ไว้ในตัว ตรวจทั้ง port และเนื้อหาของแอปพลิเคชัน
- **Web Application Firewall (WAF)** เช่น AWS WAF หรือ Cloudflare WAF ที่บล็อก request ซึ่งมีรูปแบบ SQL Injection หรือ XSS ก่อนถึงเว็บเซิร์ฟเวอร์

### ตัวอย่างเหตุการณ์จริง
- **WannaCry Ransomware (2017)** — มัลแวร์แพร่กระจายผ่านช่องโหว่ SMBv1 (MS17-010 / EternalBlue) องค์กรที่มี IPS อัปเดต signature ของ EternalBlue และวางไว้ระหว่างเซกเมนต์เครือข่าย สามารถทิ้งแพ็กเก็ตโจมตีได้ก่อนถึงเครื่องที่ยังไม่ได้แพตช์ ช่วยซื้อเวลาจนกว่าจะติดตั้งแพตช์ได้ครบ (เรียกว่า *virtual patching*) ส่วนองค์กรที่ไม่มีการป้องกันลักษณะนี้ มัลแวร์ลุกลามไปทั่วเครือข่ายภายในได้อย่างรวดเร็ว

---

## 🧩 ทำไมถึงสำคัญ

| ประโยชน์ | คำอธิบาย |
|---|---|
| หยุดการโจมตีแบบเรียลไทม์ | ตอบสนองอัตโนมัติทันที ไม่ต้องรอคนมาดูการแจ้งเตือน |
| Virtual Patching | ป้องกันช่องโหว่ที่รู้จักแล้วในช่วงที่ยังแพตช์ระบบไม่ได้ |
| ลดภาระทีม Security | กรองการโจมตีทั่วไป (scan, brute force, exploit ที่รู้จัก) ออกไปก่อน |
| ช่วยเรื่อง Compliance | สอดคล้องกับมาตรฐานเช่น PCI DSS (Req. 11.5), NIST SP 800-53 (SI-4) |

**IDS vs. IPS**

| | IDS | IPS |
|---|---|---|
| ตำแหน่งติดตั้ง | Out-of-band (รับสำเนาทราฟฟิกผ่าน SPAN/TAP) | Inline (ทราฟฟิกต้องผ่านตัวมัน) |
| การตอบสนอง | ตรวจจับและแจ้งเตือน (Passive) | ตรวจจับและบล็อกได้ (Active) |
| ผลกระทบเมื่อผิดพลาด | False positive แค่แจ้งเตือนเกิน | False positive บล็อกทราฟฟิกปกติ ทำให้ระบบใช้งานไม่ได้ |

**ข้อควรระวัง — False Positive และ Single Point of Failure:** IPS ที่ตั้งค่า rule เข้มเกินไปอาจบล็อกผู้ใช้จริง และเพราะติดตั้งแบบ inline หากอุปกรณ์ล่มหรือรับโหลดไม่ไหว ทราฟฟิกทั้งหมดจะหยุดตาม จึงควรปรับจูน rule สม่ำเสมอ อัปเดต signature และเลือกโหมด *fail-open* หรือ *fail-closed* ให้เหมาะกับระบบ

---

## 📚 References

1. ISC2. *CISSP Glossary.* <https://www.isc2.org/certifications/cissp/cissp-student-glossary>
2. NIST CSRC. *Glossary: intrusion prevention system (IPS).* <https://csrc.nist.gov/glossary/term/intrusion_prevention_system>
3. NIST SP 800-82 Rev. 3. *Guide to Operational Technology (OT) Security.* <https://doi.org/10.6028/NIST.SP.800-82r3>
4. NIST IR 7711. <https://doi.org/10.6028/NIST.IR.7711>
5. Scarfone, K., & Mell, P. (2007). *NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS).* <https://csrc.nist.gov/pubs/sp/800/94/final>
