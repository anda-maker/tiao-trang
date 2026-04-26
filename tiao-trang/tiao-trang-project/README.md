# เที่ยวตรัง · Tiao Trang 🌊

เว็บไซต์แนะนำการท่องเที่ยวจังหวัดตรัง — Southern Innovation Fair 2026

---

## โครงสร้างไฟล์

```
tiao-trang/
├── index.html       ← หน้าแรก (Hero Slideshow + Highlights)
├── places.html      ← สถานที่ท่องเที่ยว (Filter + Search + Modal)
├── calendar.html    ← ปฏิทินกิจกรรม
├── planner.html     ← วางแผนการท่องเที่ยว (AI Chat)
├── map.html         ← แผนที่จังหวัดตรัง
└── README.md        ← ไฟล์นี้
```

---

## วิธีเปิดใช้งานใน VS Code

### เปิดโปรเจค
1. เปิด VS Code
2. `File` → `Open Folder` → เลือกโฟลเดอร์ `tiao-trang`
3. ติดตั้ง Extension: **Live Server** (ritwickdey.LiveServer)
4. คลิกขวาที่ `index.html` → `Open with Live Server`
5. เว็บจะเปิดที่ `http://127.0.0.1:5500`

---

## สิ่งที่ต้องทำก่อน Deploy

### 1. ใส่ Claude API Key (planner.html)
เปิด `planner.html` → หาบรรทัดนี้:
```js
headers: {
  'Content-Type': 'application/json',
  // เพิ่ม 2 บรรทัดนี้:
  'x-api-key': 'sk-ant-XXXXXX',
  'anthropic-version': '2023-06-01',
},
```

### 2. รูปจาก Google Drive
รูป Hero slideshow ใช้ URL format:
```
https://drive.google.com/thumbnail?id=FILE_ID&sz=w1920
```
ไฟล์ ID ที่ใช้อยู่:
- เกาะกระดาน: `1yVH2HeHxL8kzehv5tIvsdscDpQWjHxRK`
- หอนาฬิกา: `1GmG7ziYSQ42EDUn1aSTf8-zLALNYWsIT`
- วงเวียนพะยูน: `1QQyZ1BOAL1QcQ53wLeEfEOEdPZwgrJ9g`
- ย่านเมืองเก่า: `1yjLxYCXsHSZOpiSkujOu1ukTfXTJ8UL-`

---

## Deploy บน Netlify (แนะนำ — ฟรี)

1. ไปที่ [netlify.com](https://netlify.com) → Sign up ฟรี
2. ลากโฟลเดอร์ `tiao-trang` ทั้งหมดวางในหน้า Netlify
3. รอ 30 วินาที → ได้ URL เลย เช่น `https://tiao-trang.netlify.app`

---

## Tech Stack
- HTML5 + Tailwind CSS (CDN)
- Vanilla JavaScript
- Google Maps Embed (ฟรี)
- Claude API (AI Trip Planner)
- Google Drive (รูปภาพ)

---

## Features
| หน้า | ฟีเจอร์ |
|------|---------|
| index.html | Slideshow วนรูปทุก 10 วิ · Dark/Light mode · TH/EN toggle |
| places.html | Filter 7 หมวด · Search · Sort · Modal popup |
| calendar.html | ปฏิทิน interactive · Filter กิจกรรม |
| planner.html | AI Chat (Claude API) · Quick prompts · Preset plans |
| map.html | Google Maps · Filter 10 ประเภท · Detail panel |

---

*© 2026 เที่ยวตรัง · Southern Innovation Fair 2026*
