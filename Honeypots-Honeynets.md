# Honeypots / Honeynets
### นิยามตาม [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary#h)

- Machines that exist on the network, but do not contain sensitive or valuable data, and are meant to distract and occupy maliciousor unauthorized intruders, as a means ofdelaying their attempts to accessproduction data/assets. A number ofmachines of this kind, linked together as anetwork or subnet, are referred to as a “honeynet.”
  
---

### นิยามตาม [NIST Glossary (Honeypot)](https://csrc.nist.gov/glossary/term/honeypot)

-  A system (e.g., a web server) or system resource (e.g., a file on a server) that is designed to be attractive to potential crackers and intruders, like honey is attractive to bears.
  
---

### นิยามตาม [OECD Glossary (Honeynet)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2009/02/computer-viruses-and-other-malicious-software_g1gh9f10/9789264056510-en.pdf)

- Two or more honeypots on a network form a honeynet.
  
---

### แปลไทย

#### Claude

- ระบบหรือทรัพยากรล่อที่จงใจสร้างให้ดูเป็นเป้าหมายที่น่าสนใจ เพื่อล่อให้ผู้โจมตีหรือผู้บุกรุกเข้ามา โดยผู้ดูแลระบบใช้สังเกตและบันทึกพฤติกรรมการโจมตี
- ระบบ (เช่น เว็บเซิร์ฟเวอร์) หรือทรัพยากรในระบบ (เช่น ไฟล์บนเซิร์ฟเวอร์) ที่ออกแบบให้ดึงดูดผู้บุกรุก เปรียบเหมือนน้ำผึ้งที่ดึงดูดหมี
- การเชื่อมโยง Honeypot ตั้งแต่สองระบบขึ้นไปเข้าด้วยกันภายในเครือข่าย จะเรียกว่า Honeynet

#### Gemini

- สภาพแวดล้อมหรือเครื่องแม่ข่ายที่จงใจเปิดช่องโหว่ทิ้งไว้เพื่อทำหน้าที่เป็นเหยื่อล่อ ดึงดูดให้ผู้ไม่หวังดีเข้ามาโจมตี ทำให้ผู้เชี่ยวชาญสามารถเฝ้าสังเกตการณ์และแกะรอยเทคนิคของคนร้าย เพื่อนำไปวางแผนป้องกันระบบจริงได้อย่างรัดกุมยิ่งขึ้น
- ทรัพยากรไอทีหรือระบบจำลอง (เช่น เว็บเซิร์ฟเวอร์ หรือไฟล์ข้อมูล) ที่ถูกสร้างขึ้นมาเพื่อล่อตาล่อใจผู้เจาะระบบให้เข้ามาติดกับ ไม่ต่างอะไรกับการใช้น้ำผึ้งเป็นตัวล่อหมี
- Honeynet หมายถึงเครือข่ายที่ประกอบด้วย Honeypot จำนวนตั้งแต่สองระบบขึ้นไป ซึ่งเชื่อมต่อกันอยู่บนเครือข่าย
---

### ตัวอย่าง

**Honeypot**

- Cowrie: honeypot สำหรับ SSH/Telnet ที่บันทึกการเดารหัสผ่าน และคำสั่งที่ผู้โจมตีพิมพ์เข้ามา
- Dionaea: honeypot ที่ใช้ดักจับมัลแวร์ที่แพร่ผ่านช่องโหว่ของบริการเครือข่าย
  
**Honeynet**

- T-Pot: แพลตฟอร์มที่รวบรวม Honeypot หลายประเภทไว้ในระบบเดียวกัน เพื่อดึงดูดผู้บุกรุกและเก็บข้อมูลพฤติกรรมการโจมตี พร้อมเครื่องมือสำหรับวิเคราะห์และแสดงผลข้อมูล ซึ่งสามารถนำไปใช้สร้างระบบ Honeynet ได้
- The Honeynet Project: องค์กรวิจัยด้านความปลอดภัยที่ไม่แสวงหากำไร ใช้ honeynet จับพฤติกรรมของผู้โจมตีจริง แล้วเผยแพร่ผลวิเคราะห์ให้คนในวงการนำไปป้องกันระบบ

**ตัวอย่างสถานการณ์**

- ตัวอย่างสถานการณ์: บริษัทตั้งเซิร์ฟเวอร์ปลอมที่ดูเหมือนฐานข้อมูลลูกค้าในเครือข่ายภายใน ไม่มีพนักงานต้องใช้งาน ดังนั้นถ้ามีการเชื่อมต่อเข้ามา ทีม security จะรู้ทันทีว่ามีผู้บุกรุกหรือมัลแวร์กำลังสแกนเครือข่าย
