# ParkPin: จำที่จอด

[English](README.md) | [ภาษาไทย](README.th.md)

ParkPin คือ prototype เว็บแอปแบบ mobile-first สำหรับช่วยจำว่าคุณจอดรถไว้ตรงไหน ทั้งตำแหน่ง GPS ชั้น โซน ช่องจอด รถที่ใช้ รูปจุดสังเกตแบบ placeholder และโน้ตช่วยจำ เหมาะกับห้าง สนามบิน และลานจอดขนาดใหญ่ที่มักลืมว่าจอดรถไว้ชั้นไหนโซนอะไร

Repository: https://github.com/papayiw-git/parkpin  
Release: https://github.com/papayiw-git/parkpin/releases/tag/v0.1.0

> สถานะ: functional prototype พร้อม design mockup ไฟล์ `ParkPin.dc.html` คือแอปหลักที่ทำงานได้จริง ส่วน GPS กล้อง แผนที่ notification และ service worker เป็นการจำลองเพื่อใช้ใน prototype

## ภาพประกอบ

![ParkPin design overview](screenshots/parkpin-design-overview.png)

| แบบ A: แอปหลักที่ทำงานได้ | แบบ B: design mockup |
| --- | --- |
| ![ParkPin แบบ A](screenshots/parkpin-direction-a.png) | ![ParkPin แบบ B](screenshots/parkpin-direction-b-th.png) |

## ไฟล์ที่ส่งมอบ

| ไฟล์ | ใช้ทำอะไร | จำเป็นต่อการรัน |
| --- | --- | --- |
| `ParkPin.dc.html` | แบบ A prototype หลักที่มี UI สองภาษา interaction จริง เก็บข้อมูลใน localStorage และมี flow บันทึกที่จอด แก้ไข นำทางกลับ และทำเครื่องหมายว่าพบรถแล้ว | ใช่ |
| `ParkPin Overview.dc.html` | บอร์ดรวมหลายหน้าจอหลักของ ParkPin ใช้สำหรับส่งต่อดีไซน์และสร้างภาพประกอบ README | ไม่บังคับ |
| `ParkPin Direction B.dc.html` | แบบ B design mockup ไฮไฟอีกทิศทางหนึ่ง โทนมืด เน้นแผนที่และ bottom sheet | ไม่บังคับ |
| `support.js` | runtime สำหรับเปิดไฟล์ `.dc.html` ต้องอยู่ในโฟลเดอร์เดียวกัน | ใช่ |
| `README.md` / `README.th.md` | เอกสารภาษาอังกฤษและภาษาไทย | ไม่ |

## ฟีเจอร์หลัก

- บันทึกที่จอดพร้อมชั้น โซน ช่องจอด รถ พิกัด จุดสังเกต และโน้ตช่วยจำ
- แสดงการ์ด "Parked now" พร้อม mini-map ระยะทาง และประวัติที่จอดล่าสุด
- มีขั้นตอนนำทางกลับไปหารถแบบ step-by-step
- ทำเครื่องหมายว่าพบรถแล้ว และเก็บประวัติย้อนหลัง
- สลับภาษาไทยและอังกฤษได้ โดยบันทึกค่าที่เลือกไว้ใน `localStorage`
- เปิดใช้งานในเบราว์เซอร์ได้ทันทีโดยไม่ต้อง build

## วิธีรัน

1. เก็บ `ParkPin.dc.html`, `ParkPin Overview.dc.html`, `ParkPin Direction B.dc.html` และ `support.js` ไว้ในโฟลเดอร์เดียวกัน
2. เปิด `ParkPin.dc.html` ด้วยเบราว์เซอร์รุ่นใหม่
3. หากต้องการให้โหลด font และ runtime นิ่งที่สุด ให้ serve โฟลเดอร์ด้วย static server

## ข้อมูลและส่วนที่จำลอง

prototype เก็บข้อมูลในเบราว์เซอร์ด้วย localStorage ภายใต้ key `parkpin.*`

ส่วนต่อไปนี้เป็นการจำลอง:

- GPS ใช้พิกัดตัวอย่าง
- แผนที่เป็น schematic ไม่ใช่ live map provider
- กล้องและรูปถ่ายเป็น placeholder
- notification แสดงเป็น reminder banner ภายในแอป
- แบบ B เป็น design mockup ไม่ใช่แอปที่ wire ครบทุก flow

## License

MIT License ดูรายละเอียดใน [LICENSE](LICENSE)
