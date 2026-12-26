# 🧊 รูบิค 3D ฝึกแก้สำหรับเด็ก PRO (3D Rubik's Tutor PRO)

![Preview](./assets/og-preview.png)

เว็บแอปพลิเคชัน **PWA (Progressive Web App)** สำหรับฝึกแก้รูบิค 3 มิติ ปัดหมุนตรงบนลูกบาศก์ได้ทุกแถว (รวมแถวกลาง M, E, S) พร้อม **ระบบตรวจจับมุมที่ผิด 3D**, **กล้องสแกนสีรูบิคจริง 6 ด้าน (CIELAB)** และ **โหมดเหนือเซียน Kociemba Two-Phase ระดับแชมป์โลก** — ออกแบบแบบ Zero-Build พร้อมอัปโหลดขึ้น **GitHub Pages** ใช้งานได้ทันที!

## ✨ ฟีเจอร์หลัก

- **🧩 รองรับรูบิคหลายขนาด (2×2, 3×3, 4×4, 5×5, 6×6)** *(อัปเกรด v3.0!)*
  - สลับขนาดได้ทันที 1 คลิก ปัดหมุนได้ครบทุกแถวนอก-แถวในด้วย 1–2 นิ้ว พร้อมสุ่มสี คำใบ้ลูกศร 3D และแก้ออโต้ 120 FPS
- **📘 โหมดพื้นฐาน Step 1–7 (MoYu Beginner's Method)** *(อัปเกรด v2.0!)*
  - แสดงแถบความคืบหน้า Step 1 ถึง Step 7 พร้อมสูตรและคำอธิบายภาษาไทยเข้าใจง่าย และคู่มือย่อเปิดดูได้ตลอดเวลา
- **⚡ 3D 120 FPS + โมเดล Speedcube สมจริง + แสง Color-True** *(อัปเกรด v2.0!)*
  - แผ่นสีนูนมน 3D (Beveled Tiles) ผิวซาตินแมตต์ + แสงสมดุล 360° แยกสีขาว/เหลือง และ แดง/ส้ม ชัดเจนไม่สับสน
  - **✌️ สองนิ้วหมุนรอบลูก 360° (Trackball Inertia)**: 1 นิ้วปัดหมุนแถว, 2 นิ้วลากหมุนดูหน้า-หลัง-ข้าง-บน-ล่างได้อิสระพร้อมถ่างซูม (คลิกขวาบนคอมพิวเตอร์)
- **🛡️ ระบบตรวจจับมุมที่ผิด (3D Wrong-Corner Detector)** *(ใหม่!)*
  - ตรวจจับความผิดปกติของมุมทั้ง 8 มุมแบบเรียลไทม์และแบบเจาะลึก:
    1. **มุมบิดฝืนทางคณิตศาสตร์ (Corner Twist Parity)**: คำนวณผลรวม `sum(co) % 3` บอกทิศทางบิดแก้จริง (`↻ ตามเข็ม` / `↺ ทวนเข็ม`) และมีปุ่ม **🔧 บิดแก้อัตโนมัติ**
    2. **มุมสลับด้านซ้าย-ขวา (Mirrored / Chiral Corner)**: ตรวจจับสติกเกอร์มุมที่เรียงสลับด้าน พร้อมปุ่ม **🔧 สลับสีแก้ให้ในคลิกเดียว**
    3. **สีเป็นไปไม่ได้ / มุมซ้ำกัน**: แจ้งเตือนมุมที่มีสีซ้ำ สีตรงข้ามติดกัน หรือขาดมุมคู่ใด
  - **ไฮไลต์กรอบแดงเรืองแสงบน 3D** พร้อมปุ่ม **🎥 ส่องมุมนี้** ที่หันกล้องไปจ้องมุมที่ผิดทันที
- **👑⚡ โหมดเหนือเซียน (Kociemba Two-Phase Engine)**
  - ลดขั้นตอนเหลือ ~20–27 ขั้น พร้อม **แผนที่ชื่อขั้นตอนจำง่ายภาษาไทย** และแบ่งชุดคำท่องจำ (Memory Chunks)
- **📷 กล้องสแกนสีรูบิคจริง 6 ด้าน (CIELAB + Adaptive Calibration)**
  - ระบบตัดแสงสะท้อน + คาลิเบรตจุดกลาง 6 สี + จัดสรรสมดุลสีครบ 9/9 ทุกสีอัตโนมัติ
- **🎮 โหมดเล่นฝึก & ด่านฝึกสำหรับเด็ก**
  - ลูกศรสีทอง 3D นำทางทีละขั้น, โหมดแก้ออโต้ตั้งเวลาได้ (เวลา/ครั้ง หรือ Speed เวลารวม 1 วิ – 10 นาที), ขยาย 3D เต็มจอ
- **📲 รองรับ PWA เต็มรูปแบบ**
  - ติดตั้งลงหน้าจอโฮมบน iPhone, iPad, Android และคอมพิวเตอร์ พร้อมไอคอนครบทุกขนาดและ Service Worker

## 🚀 วิธีนำไปอัปโหลดลง GitHub Pages (พร้อมใช้ทันที)

1. แตกไฟล์ `.zip` นี้ลงในโฟลเดอร์โปรเจกต์ของคุณ
2. อัปโหลดไฟล์ทั้งหมดขึ้น Repository บน GitHub (เช่น `https://github.com/metawat888/rubik-3d-pro`)
3. ไปที่ **Settings → Pages → Build and deployment**
4. เลือก **Source: Deploy from a branch**, Branch: `main`, Folder: `/ (root)` แล้วกด **Save**
5. รอประมาณ 1 นาที เปิดลิงก์ GitHub Pages และกดปุ่ม **📲 ติดตั้งแอป** ได้ทันที!

## 📁 โครงสร้างไฟล์ในโปรเจกต์

```text
rubik-3d-pro-app/
├── index.html                    # แอปหลัก (3D Three.js + ระบบตรวจจับมุมที่ผิด + Kociemba)
├── manifest.webmanifest          # ไฟล์ตั้งค่า PWA
├── sw.js                         # Service Worker สำหรับแคชและติดตั้งแอป
├── favicon.ico                   # ไอคอนเบราว์เซอร์ (16/32/48px)
├── .nojekyll                     # ป้องกัน GitHub Pages ข้ามไฟล์
├── .gitignore
├── LICENSE                       # MIT License
├── README.md
└── assets/
    ├── og-preview.png            # ภาพปกแชร์ลิงก์ (1200x630)
    └── icons/
        ├── icon-1024.png         # ไอคอนหลักความละเอียดสูง
        ├── icon-512.png          # ไอคอน PWA 512px
        ├── icon-512-maskable.png # ไอคอน Android Adaptive 512px
        ├── icon-192.png          # ไอคอน PWA 192px
        ├── icon-192-maskable.png # ไอคอน Android Adaptive 192px
        ├── apple-touch-icon.png  # ไอคอน iOS/iPadOS 180px
        ├── favicon-32x32.png
        ├── favicon-16x16.png
        └── icon.svg              # ไอคอนเวกเตอร์สำรอง
```

## 📄 License

MIT License © 2026


## คลังรูบิค 3D ครบ 100 แบบ (10 กลุ่ม • PRO v3.3)
- กลุ่มที่ 1: Cube Puzzles (2×2–10×10, 17×17)
- กลุ่มที่ 2: Cuboids (Floppy, Domino, Tower, 2×2×4, 2×2×5, 3×3×4, 3×3×5, 4×4×3, 4×4×5, 1×2×3)
- กลุ่มที่ 3: Pyramid Puzzles (Pyraminx, Master, Professor, Royal, Vulcano, Duo, Pyramorphix, Mastermorphix, Megamorphix, Dinomorphix)
- กลุ่มที่ 4: Minx Puzzles (Kilominx, Megaminx, Master Kilominx, Gigaminx, Teraminx, Petaminx, Examinx, Zettaminx, Starminx, Tuttminx)
- กลุ่มที่ 5: Shape Mods (Mirror, Ghost, Axis, Fisher, Windmill, Void, Picture, Barrel, Bump, Cuboctahedron)
- กลุ่มที่ 6: Special Mechanism Puzzles (Skewb, Super Skewb, Ivy, Rex, Redi, Dino, Helicopter, Curvy Copter, Curvy Copter Plus, Latch)
- กลุ่มที่ 7: Octahedron & Icosahedron (FTO, CTO, 3×3 Octahedron, Pyraminx Crystal, Dogic, Clover Icosahedron, Crystal Pyraminx, Hexaminx, Rhombic Dodecahedron, 4×4 Rhombic Dodecahedron)
- กลุ่มที่ 8: Star & Dodecahedron Puzzles (Curvy Starminx, Pentultimate, Master Pentultimate, Bauhinia, Crazy Megaminx, Bubbleminx, Arleminx, Pentagram, Starminx II, Rayminx)
- กลุ่มที่ 9: Complex Turning Puzzles (Square-1, Super Square-1, Mixup, Mixup Plus, Clover, Clover Plus, Insanity, Bermuda, Camouflage, Roadblock)
- กลุ่มที่ 10: Creative & Special Puzzles (Dreidel, Tangram, Bagua, Octo Star, Wheel of Time, Wheel of Wisdom, Scopperil, Caneball, 4×4 Hexagonal Dipyramid, Corner Twist Pyraminx)
