# 🎮 Persona 3 Portfolio Website

เว็บไซต์ Portfolio ส่วนตัวที่ได้แรงบันดาลใจจากเกม **Persona 3** พร้อมด้วย UI/UX ที่มีเอกลักษณ์และ Animation ที่สวยงาม

![Persona 3 Theme](https://img.shields.io/badge/Theme-Persona%203-red?style=for-the-badge)
![React](https://img.shields.io/badge/React-19.2.4-blue?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-8.0.1-purple?style=for-the-badge&logo=vite)

---

## 📋 สารบัญ

- [คุณสมบัติ](#-คุณสมบัติ)
- [เทคโนโลยีที่ใช้](#-เทคโนโลยีที่ใช้)
- [การติดตั้ง](#-การติดตั้ง)
- [การใช้งาน](#-การใช้งาน)
- [โครงสร้างหน้าเว็บ](#-โครงสร้างหน้าเว็บ)
- [การควบคุม](#-การควบคุม)
- [การปรับแต่ง](#-การปรับแต่ง)

---

## ✨ คุณสมบัติ

- 🎨 **UI สไตล์ Persona 3** - ออกแบบตามธีมเกม Persona 3 อย่างสมบูรณ์
- 🎬 **Page Transitions** - เอฟเฟกต์การเปลี่ยนหน้าที่สวยงามด้วย Framer Motion
- 🎮 **Keyboard Navigation** - ควบคุมด้วยคีย์บอร์ดแบบเกม
- 📱 **Responsive Design** - รองรับการแสดงผลบนหลายขนาดหน้าจอ
- 🎥 **Video Backgrounds** - พื้นหลังเป็นวิดีโอที่เคลื่อนไหว
- ⚡ **Fast Performance** - สร้างด้วย Vite เพื่อความเร็วสูงสุด

---

## 🛠 เทคโนโลยีที่ใช้

| เทคโนโลยี | เวอร์ชัน | คำอธิบาย |
|-----------|---------|----------|
| **React** | 19.2.4 | JavaScript Library สำหรับสร้าง UI |
| **Vite** | 8.0.1 | Build Tool ที่รวดเร็ว |
| **React Router** | 7.14.0 | การจัดการ Routing |
| **Framer Motion** | 12.38.0 | Animation Library |
| **ESLint** | 9.39.4 | Code Linting |

---

## 📦 การติดตั้ง

### ข้อกำหนดเบื้องต้น

- Node.js (เวอร์ชัน 16 ขึ้นไป)
- npm หรือ yarn

### ขั้นตอนการติดตั้ง

1. **Clone Repository**
   ```bash
   git clone <repository-url>
   cd persona3-website
   ```

2. **ติดตั้ง Dependencies**
   ```bash
   npm install
   ```

3. **ดาวน์โหลด Assets** (สำคัญ!)
   
   ดาวน์โหลดไฟล์วิดีโอและรูปภาพจาก Google Drive:
   ```
   https://drive.google.com/drive/folders/1_dVxHVTJO_YtMAo9ia7wnja1XY0nImr5?usp=drive_link
   ```
   
   วางไฟล์ทั้งหมดในโฟลเดอร์ `src/assets/`

4. **รันโปรเจ็ค**
   ```bash
   npm run dev
   ```

5. **เปิดเว็บไซต์**
   
   เปิดเบราว์เซอร์และไปที่: `http://localhost:5173/`

---

## 🚀 การใช้งาน

### คำสั่ง npm

```bash
# รัน Development Server
npm run dev

# Build สำหรับ Production
npm run build

# Build แบบ Watch Mode
npm run build:watch

# Preview Production Build
npm run preview

# ตรวจสอบโค้ดด้วย ESLint
npm run lint
```

---

## 🗂 โครงสร้างหน้าเว็บ

### 1. **หน้าเมนูหลัก** (`/`)

หน้าแรกที่แสดงเมนูหลักสไตล์ Persona 3

**คุณสมบัติ:**
- วิดีโอพื้นหลังแบบ Loop
- เมนูแบบ Interactive พร้อม Animation
- เอฟเฟกต์ Glow และ Shadow
- ชื่อ Portfolio ที่มุมบนซ้าย

**เมนูที่มี:**
- 📖 **ABOUT ME** - ข้อมูลส่วนตัว
- 📄 **RESUME** - ประวัติการศึกษาและทักษะ
- 🔗 **GITHUB LINK** - ลิงก์ไปยัง GitHub
- 📱 **SOCIALS** - โซเชียลมีเดีย
- 💼 **SIDE PROJECTS** - โปรเจ็คส่วนตัว

---

### 2. **หน้า About Me** (`/about`)

แสดงข้อมูลส่วนตัวในรูปแบบ 3 หมวดหมู่

**คุณสมบัติ:**
- เลือกดูข้อมูลได้ 3 หมวด (ABOUT ME, FUN FACT, WEIRD FACT)
- กด Enter เพื่อแสดงรายละเอียด
- แสดงรูปภาพประกอบ
- Panel แบบ Animated

**โครงสร้าง:**
- **LEADER** - About Me (ข้อมูลพื้นฐาน)
- **PARTY** - Fun Fact About Me (ข้อเท็จจริงน่าสนใจ)
- **PARTY** - Weird Fact About Me (ข้อเท็จจริงแปลกๆ)

---

### 3. **หน้า Resume** (`/resume`)

แสดงประวัติการศึกษา ทักษะ และประสบการณ์

**คุณสมบัติ:**
- แสดงรายการแบบ Card
- Panel รายละเอียดด้านขวา
- Rank System
- Progress Tracking

**หมวดหมู่:**
1. **EDUCATION** - การศึกษา (Rank 3)
2. **SKILLS** - ทักษะ (Rank 4)
3. **PROJECTS** - โปรเจ็ค (Rank 5)
4. **EXPERIENCE** - ประสบการณ์ (Rank 2)

---

### 4. **หน้า Socials** (`/socials`)

แสดงช่องทางโซเชียลมีเดียและสถิติ

**คุณสมบัติ:**
- แสดงข้อมูล 3 แพลตฟอร์ม (Twitch, Instagram, TikTok)
- สถิติ Followers และ Views
- ลิงก์ไปยังโพสต์/วิดีโอ
- Info Bar แบบ Interactive

**แพลตฟอร์ม:**
- 🎮 **TWITCH** - สตรีมมิ่ง
- 📷 **INSTAGRAM** - รูปภาพและโพสต์
- 🎵 **TIKTOK** - วิดีโอสั้น

---

## ⌨️ การควบคุม

### 🎮 หน้าเมนูหลัก

| ปุ่ม | การทำงาน |
|------|----------|
| `↑` / `↓` | เลื่อนเลือกเมนู |
| `Enter` | เข้าสู่หน้าที่เลือก |
| `Mouse Hover` | เลือกเมนูด้วยเมาส์ |
| `Click` | เข้าสู่หน้าที่คลิก |

---

### 📖 หน้า About Me

| ปุ่ม | การทำงาน |
|------|----------|
| `↑` / `↓` | เลื่อนเลือกหมวดหมู่ |
| `Enter` / `→` | แสดงรายละเอียด |
| `←` | ซ่อนรายละเอียด / กลับหน้าเมนู |
| `ESC` / `Backspace` | กลับหน้าเมนู |
| `Mouse Hover` | เลือกหมวดหมู่ |

---

### 📄 หน้า Resume

| ปุ่ม | การทำงาน |
|------|----------|
| `↑` / `↓` | เลื่อนเลือก Card |
| `←` / `ESC` / `Backspace` | กลับหน้าเมนู |
| `Mouse Hover` | เลือก Card |

---

### 📱 หน้า Socials

| ปุ่ม | การทำงาน |
|------|----------|
| `↑` / `↓` | เลื่อนเลือกแพลตฟอร์ม (ซ้าย) หรือ Info Bar (ขวา) |
| `←` / `→` | สลับระหว่างซ้าย-ขวา |
| `Enter` | เปิดลิงก์ในแท็บใหม่ |
| `ESC` / `Backspace` | กลับหน้าเมนู |
| `Mouse Hover` | เลือกรายการ |

---

## 🎨 การปรับแต่ง

### แก้ไขข้อมูลส่วนตัว

#### 1. **ชื่อ Portfolio** (`src/P3Menu.jsx`)

```javascript
<div className="p3-name-tag">
  <span>jade's</span>      // เปลี่ยนชื่อของคุณ
  <span>persona</span>
</div>
```

#### 2. **ข้อมูล About Me** (`src/AboutMe.jsx`)

```javascript
const REVEAL_CONTENT = [
  {
    upper: ["name moneybagg", "age:23"],  // แก้ไขข้อมูลส่วนตัว
    lower: "major: computer science",
  },
  // ... เพิ่มข้อมูลอื่นๆ
];
```

#### 3. **ข้อมูล Socials** (`src/Socials.jsx`)

```javascript
const ITEMS = [
  {
    label: "TWITCH",
    handle: "@yourname",              // เปลี่ยนเป็น handle ของคุณ
    href: "https://twitch.tv/yourname", // เปลี่ยน URL
    stats: [
      { tag: "FOL", value: "1.2K", color: "#9147ff" }, // อัพเดทสถิติ
    ],
  },
  // ... แก้ไข Instagram และ TikTok
];
```

#### 4. **ข้อมูล Resume** (`src/ResumePage.jsx`)

```javascript
const EDUCATION_ROWS = [
  { index: "01", title: "General Education", status: "Complete" },
  // เพิ่มหรือแก้ไขรายการการศึกษา
];
```

---

### เปลี่ยนสีธีม

แก้ไขสีหลักใน CSS ของแต่ละไฟล์:

```css
/* สีหลัก Persona 3 */
#c4001a  /* แดง */
#3ce2ff  /* ฟ้า */
#0047FF  /* น้ำเงิน */
#ffffff  /* ขาว */
```

---

### เพิ่มหน้าใหม่

1. สร้างไฟล์ Component ใหม่ใน `src/`
2. เพิ่ม Route ใน `src/App.jsx`:

```javascript
<Route
  path="/newpage"
  element={
    <PageTransition>
      <NewPage />
    </PageTransition>
  }
/>
```

3. เพิ่มเมนูใน `src/P3Menu.jsx`:

```javascript
const ITEMS = [
  // ... เมนูเดิม
  { 
    id: "newpage", 
    label: "NEW PAGE", 
    page: "newpage", 
    fontSize: 70, 
    offsetX: 0, 
    offsetY: 0, 
    skew: -5, 
    skewY: 8 
  },
];
```

---

## 📁 โครงสร้างโปรเจ็ค

```
persona3-website/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/          # รูปภาพและวิดีโอ
│   ├── App.jsx          # Main App Component
│   ├── App.css          # Global Styles
│   ├── main.jsx         # Entry Point
│   ├── P3Menu.jsx       # หน้าเมนูหลัก
│   ├── AboutMe.jsx      # หน้า About Me
│   ├── ResumePage.jsx   # หน้า Resume
│   ├── Socials.jsx      # หน้า Socials
│   ├── PageTransition.jsx  # Transition Effects
│   └── index.css        # Base Styles
├── package.json
├── vite.config.js
└── README.md
```

---

## 🎯 Tips & Tricks

### Performance

- ใช้ `lazy loading` สำหรับรูปภาพขนาดใหญ่
- Optimize วิดีโอให้มีขนาดเล็กลง (แนะนำ H.264, 720p)
- ใช้ `webp` แทน `png` สำหรับรูปภาพ

### Accessibility

- เพิ่ม `alt` text ให้รูปภาพทั้งหมด
- ใช้ `aria-label` สำหรับปุ่มที่ไม่มีข้อความ
- รองรับ Keyboard Navigation

### SEO

- เพิ่ม Meta Tags ใน `index.html`
- ใช้ Semantic HTML
- เพิ่ม `sitemap.xml`

---

## 🐛 การแก้ปัญหา

### วิดีโอไม่แสดง

1. ตรวจสอบว่าดาวน์โหลดไฟล์จาก Google Drive แล้ว
2. ตรวจสอบชื่อไฟล์ใน `src/assets/`
3. ตรวจสอบ import path ในไฟล์ Component

### Animation ช้า

1. ลด `transition duration` ใน CSS
2. ใช้ `will-change` property
3. ตรวจสอบ GPU acceleration

### Build Error

```bash
# ลบ node_modules และติดตั้งใหม่
rm -rf node_modules package-lock.json
npm install

# Clear Vite cache
rm -rf .vite
npm run dev
```

---

## 📝 License

MIT License - ใช้งานได้อย่างอิสระ

---

## 🙏 Credits

- **Persona 3** - Atlus (แรงบันดาลใจ UI/UX)
- **Fonts** - Google Fonts (Anton, Bebas Neue, Barlow Condensed)
- **Icons** - Custom Design

---

## 📧 ติดต่อ

หากมีคำถามหรือข้อเสนอแนะ สามารถติดต่อได้ที่:

- GitHub: [Your GitHub]
- Email: [Your Email]
- Twitter: [Your Twitter]

---

**Made with ❤️ and Persona 3 vibes**
