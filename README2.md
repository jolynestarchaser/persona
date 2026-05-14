# 🔧 Technical Documentation - Persona 3 Portfolio

เอกสารนี้อธิบายการทำงานภายในของโปรเจ็ค รวมถึงตัวแปร ฟังก์ชัน และการควบคุมของแต่ละ Component

---

## 📑 สารบัญ

1. [Architecture Overview](#-architecture-overview)
2. [State Management](#-state-management)
3. [Component Details](#-component-details)
4. [Event Handling](#-event-handling)
5. [Animation System](#-animation-system)
6. [Data Structures](#-data-structures)

---

## 🏗 Architecture Overview

### โครงสร้างแอปพลิเคชัน

```
App.jsx (Main Router)
├── MenuScreen (หน้าเมนูหลัก)
│   └── P3Menu Component
├── AboutMe (หน้าข้อมูลส่วนตัว)
├── ResumePage (หน้าประวัติการศึกษา)
├── Socials (หน้าโซเชียลมีเดีย)
└── PageTransition (Wrapper สำหรับ Animation)
```

### Technology Stack

```javascript
// main.jsx - Entry Point
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'

// BrowserRouter ใช้สำหรับ Routing
// StrictMode ใช้สำหรับ Development Warnings
```

---

## 🎮 State Management

### React Hooks ที่ใช้

#### 1. **useState** - จัดการ State ท้องถิ่น

```javascript
const [active, setActive] = useState(0)           // เลือกรายการปัจจุบัน
const [mounted, setMounted] = useState(false)     // ตรวจสอบ Component โหลดแล้ว
const [revealed, setRevealed] = useState(false)   // แสดง/ซ่อน Panel
const [activeInfoBar, setActiveInfoBar] = useState(0)  // เลือก Info Bar
const [focus, setFocus] = useState("left")        // ตำแหน่ง Focus (left/right)
```

#### 2. **useEffect** - Side Effects

```javascript
// ตั้งค่า Mounted State หลังจาก Component โหลด
useEffect(() => {
  const t = setTimeout(() => setMounted(true), 60)
  return () => clearTimeout(t)
}, [])

// ฟังการกดปุ่ม Keyboard
useEffect(() => {
  const onKey = (e) => {
    if (e.key === "ArrowUp") setActive(i => Math.max(0, i - 1))
    if (e.key === "ArrowDown") setActive(i => Math.min(ITEMS.length - 1, i + 1))
    if (e.key === "Enter") onNavigate?.(ITEMS[active].page)
  }
  window.addEventListener("keydown", onKey)
  return () => window.removeEventListener("keydown", onKey)
}, [active])
```

#### 3. **useNavigate** - Router Navigation

```javascript
import { useNavigate } from "react-router-dom"

const navigate = useNavigate()

// ไปหน้าอื่น
navigate("/about")

// กลับหน้าก่อนหน้า
navigate(-1)
```

#### 4. **useLocation** - ติดตามเส้นทาง

```javascript
import { useLocation } from "react-router-dom"

const location = useLocation()
// location.pathname = "/about"
```

---

## 📦 Component Details

### 1️⃣ **P3Menu.jsx** - หน้าเมนูหลัก

#### ตัวแปรหลัก

```javascript
const ITEMS = [
  { 
    id: "about",
    label: "ABOUT ME",
    page: "about",
    fontSize: 80,        // ขนาดตัวอักษร
    offsetX: 0,          // ระยะห่างแนวนอน
    offsetY: 0,          // ระยะห่างแนวตั้ง
    skew: -6,            // มุมเอียง X
    skewY: 10            // มุมเอียง Y
  },
  // ... เมนูอื่นๆ
]

const CLIP_SHAPES = [
  (w, h) => `polygon(0px 0px, ${w}px ${h * 0.5}px, 0px ${h}px)`,
  // ... รูปร่าง Clip Path อื่นๆ
]
```

#### State Variables

```javascript
const [active, setActive] = useState(0)           // เมนูที่เลือก
const [mounted, setMounted] = useState(false)     // โหลดเสร็จแล้ว
const [animKey, setAnimKey] = useState(0)         // ทริกเกอร์ Animation
```

#### ฟังก์ชันหลัก

```javascript
// ฟังก์ชันเลือกเมนู
const activate = (idx) => {
  setActive(idx)
  setAnimKey(k => k + 1)  // ทริกเกอร์ Animation ใหม่
}

// ฟังก์ชันนำทาง
const onNavigate = (page) => {
  navigate(`/${page}`)
}
```

#### Event Handlers

```javascript
// Keyboard Navigation
if (e.key === "ArrowUp")   activate(Math.max(0, active - 1))
if (e.key === "ArrowDown") activate(Math.min(ITEMS.length - 1, active + 1))
if (e.key === "Enter")     onNavigate?.(ITEMS[active].page)

// Mouse Events
onClick={() => onNavigate?.(item.page)}
onMouseEnter={() => activate(i)}
```

---

### 2️⃣ **AboutMe.jsx** - หน้าข้อมูลส่วนตัว

#### ตัวแปรข้อมูล

```javascript
const CHARS = [char1, char2, char3]  // รูปภาพตัวละคร
const MAIN_IMAGES = [mainm, mainm2, mainf]  // รูปภาพหลัก

const REVEAL_CONTENT = [
  {
    upper: ["name moneybagg", "age:23"],  // ข้อมูลบน
    lower: "major: computer science",      // ข้อมูลล่าง
  },
  // ... ข้อมูลอื่นๆ
]

const ROLES = [
  { 
    text: "LEADER", 
    color: "#e8c100",
    bg: "rgba(232,193,0,0.12)",
    border: "rgba(232,193,0,0.5)"
  },
  // ... บทบาทอื่นๆ
]

const ITEMS = [
  {
    id: "twitch",
    label: "ABOUT ME",
    handle: "@yourname",
    href: "https://twitch.tv/yourname",
    icon: "🎮",
    barIcon: icon1,
    bars: 1,
    newBars: [0],
    counts: ["56"],
    links: ["twitch.tv/videos/2041837265"],
    stats: [
      { tag: "FOL", value: "1.2K", color: "#9147ff" },
      { tag: "VWR", value: "042", color: "#bf94ff" },
    ],
  },
  // ... รายการอื่นๆ
]
```

#### State Variables

```javascript
const [active, setActive] = useState(0)           // หมวดหมู่ที่เลือก
const [mounted, setMounted] = useState(false)     // โหลดเสร็จแล้ว
const [revealed, setRevealed] = useState(false)   // แสดงรายละเอียด
```

#### Keyboard Controls

```javascript
if (e.key === "ArrowUp")    setActive(i => Math.max(0, i - 1))
if (e.key === "ArrowDown")  setActive(i => Math.min(ITEMS.length - 1, i + 1))
if (e.key === "Enter")      setRevealed(true)     // แสดง Panel
if (e.key === "ArrowRight") setRevealed(true)     // แสดง Panel
if (e.key === "ArrowLeft") {
  if (revealed) setRevealed(false)                // ซ่อน Panel
  else navigate(-1)                               // กลับหน้า
}
if (e.key === "Escape" || e.key === "Backspace") navigate(-1)
```

---

### 3️⃣ **ResumePage.jsx** - หน้า Resume

#### ตัวแปรข้อมูล

```javascript
const ITEMS = [
  { 
    id: "i", 
    badge: "I",
    title: "EDUCATION",
    subtitle: "University / Coursework",
    rank: 3  // ลำดับความสำคัญ
  },
  { id: "ii", badge: "II", title: "SKILLS", subtitle: "Frontend / Design / UI", rank: 4 },
  { id: "iii", badge: "III", title: "PROJECTS", subtitle: "Featured Work", rank: 5 },
  { id: "iv", badge: "IV", title: "EXPERIENCE", subtitle: "Internships / Roles", rank: 2 },
]

const EDUCATION_ROWS = [
  { index: "01", title: "General Education", status: "Complete" },
  { index: "02", title: "Computer Science Core", status: "In Progress" },
  { index: "03", title: "Elective Track", status: "Queued" },
  { index: "04", title: "Capstone Prep", status: "Pending" },
]
```

#### State Variables

```javascript
const [active, setActive] = useState(1)           // Card ที่เลือก
const [mounted, setMounted] = useState(false)     // โหลดเสร็จแล้ว
```

#### Keyboard Controls

```javascript
if (e.key === "ArrowUp")   setActive((i) => Math.max(0, i - 1))
if (e.key === "ArrowDown") setActive((i) => Math.min(ITEMS.length - 1, i + 1))
if (e.key === "ArrowLeft") navigate(-1)
if (e.key === "Escape" || e.key === "Backspace") navigate(-1)
```

---

### 4️⃣ **Socials.jsx** - หน้าโซเชียลมีเดีย

#### ตัวแปรข้อมูล

```javascript
const CHARS = [char1, char2, char3]  // ตัวละคร

const ROLES = [
  { text: "LEADER", color: "#e8c100", bg: "rgba(232,193,0,0.12)", border: "rgba(232,193,0,0.5)" },
  { text: "PARTY", color: "#4a8fff", bg: "rgba(74,143,255,0.12)", border: "rgba(74,143,255,0.5)" },
  { text: "PARTY", color: "#4a8fff", bg: "rgba(74,143,255,0.12)", border: "rgba(74,143,255,0.5)" },
]

const ITEMS = [
  {
    id: "twitch",
    label: "TWITCH",
    handle: "@yourname",
    href: "https://twitch.tv/yourname",
    icon: "🎮",
    barIcon: icon1,
    bars: 1,                              // จำนวน Info Bar
    newBars: [0],                         // ตำแหน่ง "NEW" Badge
    counts: ["56"],                       // จำนวน Views
    links: ["twitch.tv/videos/2041837265"],  // ลิงก์ไปยังโพสต์
    stats: [
      { tag: "FOL", value: "1.2K", color: "#9147ff" },
      { tag: "VWR", value: "042", color: "#bf94ff" },
    ],
  },
  // ... Instagram, TikTok
]
```

#### State Variables

```javascript
const [active, setActive] = useState(0)               // แพลตฟอร์มที่เลือก
const [mounted, setMounted] = useState(false)         // โหลดเสร็จแล้ว
const [activeInfoBar, setActiveInfoBar] = useState(0) // Info Bar ที่เลือก
const [focus, setFocus] = useState("left")            // Focus ซ้าย/ขวา
```

#### Keyboard Controls (ซ้าย/ขวา)

```javascript
// Focus ซ้าย (เลือกแพลตฟอร์ม)
if (focus === "left") {
  if (e.key === "ArrowUp")    setActive(i => Math.max(0, i - 1))
  if (e.key === "ArrowDown")  setActive(i => Math.min(ITEMS.length - 1, i + 1))
  if (e.key === "ArrowRight") { setFocus("right"); setActiveInfoBar(0); }
  if (e.key === "Enter")      window.open(ITEMS[active].href, "_blank")
}

// Focus ขวา (เลือก Info Bar)
if (focus === "right") {
  const barCount = ITEMS[active].bars
  if (e.key === "ArrowUp")   setActiveInfoBar(i => Math.max(0, i - 1))
  if (e.key === "ArrowDown") setActiveInfoBar(i => Math.min(barCount - 1, i + 1))
  if (e.key === "ArrowLeft") setFocus("left")
  if (e.key === "Enter")     window.open("https://" + ITEMS[active].links[activeInfoBar], "_blank")
}

// ทั่วไป
if ((e.key === "ArrowLeft" && focus === "left") || e.key === "Escape" || e.key === "Backspace") 
  navigate(-1)
```

---

### 5️⃣ **PageTransition.jsx** - Animation Transitions

#### ฟังก์ชัน Transition

```javascript
// Default Transition - 3 สีเลื่อนจากซ้ายไปขวา
function DefaultTransition() {
  const defaultBlocks = ["#0d1a3a", "#1a6aff", "#7dd4fc"]
  return defaultBlocks.map((color, i) => (
    <motion.div
      initial={{ scaleX: 0 }}
      animate={{ scaleX: [0, 1, 1, 0] }}
      transition={{
        duration: 0.45,
        delay: i * 0.05,
        times: [0, 0.4, 0.6, 1],
        ease: [0.76, 0, 0.24, 1],
      }}
    />
  ))
}

// About Transition - 3 Panel เลื่อนจากซ้าย
function AboutTransition() {
  const panels = [
    { color: "#00184c", top: "-12vh", left: "-18vw", width: "86vw", delay: 0 },
    { color: "#53edff", top: "24vh", left: "-10vw", width: "72vw", delay: 0.05 },
    { color: "#ffffff", top: "58vh", left: "-14vw", width: "82vw", delay: 0.1 },
  ]
  // ... Animation
}

// Resume Transition - 4 Card เลื่อนจากซ้ายไปขวา
function ResumeTransition() {
  const cards = [
    { top: "14vh", color: "#0f1760", delay: 0 },
    { top: "31vh", color: "#7ff6ff", delay: 0.05 },
    { top: "48vh", color: "#ffffff", delay: 0.1 },
    { top: "65vh", color: "#0f1760", delay: 0.15 },
  ]
  // ... Animation
}

// Socials Transition - 3 Stripe เลื่อนจากบนลงล่าง
function SocialsTransition() {
  const stripes = [
    { color: "#00184c", left: "72vw", width: "24vw", delay: 0 },
    { color: "#00dff7", left: "80vw", width: "14vw", delay: 0.06 },
    { color: "#ffffff", left: "88vw", width: "8vw", delay: 0.12 },
  ]
  // ... Animation
}
```

#### Framer Motion Properties

```javascript
// initial - สถานะเริ่มต้น
initial={{ scaleX: 0, opacity: 0 }}

// animate - สถานะสุดท้าย
animate={{ scaleX: [0, 1, 1, 0], opacity: [1, 1, 0] }}

// transition - การเปลี่ยนแปลง
transition={{
  duration: 0.45,              // ระยะเวลา (วินาที)
  delay: i * 0.05,             // ความล่าช้า
  times: [0, 0.4, 0.6, 1],     // จุดเวลาของ Keyframe
  ease: [0.76, 0, 0.24, 1],    // Easing Function (Cubic Bezier)
}}
```

---

## ⌨️ Event Handling

### Keyboard Event System

#### Event Listener Setup

```javascript
useEffect(() => {
  const onKey = (e) => {
    // ตรวจสอบ e.key
    if (e.key === "ArrowUp")   { /* ... */ }
    if (e.key === "ArrowDown") { /* ... */ }
    if (e.key === "Enter")     { /* ... */ }
    if (e.key === "Escape")    { /* ... */ }
  }
  
  // เพิ่ม Event Listener
  window.addEventListener("keydown", onKey)
  
  // Cleanup
  return () => window.removeEventListener("keydown", onKey)
}, [dependencies])
```

#### Key Codes ที่ใช้

| Key | Code | ใช้ที่ |
|-----|------|-------|
| `ArrowUp` | ↑ | เลื่อนขึ้น |
| `ArrowDown` | ↓ | เลื่อนลง |
| `ArrowLeft` | ← | ไปซ้าย/กลับ |
| `ArrowRight` | → | ไปขวา/แสดง |
| `Enter` | ↵ | ยืนยัน/เปิด |
| `Escape` | ESC | ยกเลิก/กลับ |
| `Backspace` | ⌫ | กลับ |

### Mouse Events

```javascript
// Hover
onMouseEnter={() => setActive(i)}

// Click
onClick={() => {
  if (active === i) window.open(item.href, "_blank")
  else setActive(i)
}}
```

---

## 🎨 Animation System

### Framer Motion Animations

#### 1. Scale Animation

```javascript
<motion.div
  initial={{ scaleX: 0 }}
  animate={{ scaleX: 1 }}
  transition={{ duration: 0.3 }}
/>
```

#### 2. Translate Animation

```javascript
<motion.div
  initial={{ x: -500, opacity: 0 }}
  animate={{ x: 0, opacity: 1 }}
  transition={{ duration: 0.5 }}
/>
```

#### 3. Keyframe Animation

```javascript
<motion.div
  animate={{ 
    scaleX: [0, 1, 1, 0],
    opacity: [1, 1, 0]
  }}
  transition={{
    duration: 0.45,
    times: [0, 0.4, 0.6, 1]
  }}
/>
```

#### 4. Stagger Animation

```javascript
{items.map((item, i) => (
  <motion.div
    key={i}
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    transition={{ delay: i * 0.05 }}
  />
))}
```

### CSS Animations

```css
@keyframes p3-shadow-pop {
  0%   { transform: translateY(-40%) translateX(-12px) scaleX(0) scaleY(1); }
  55%  { transform: translateY(-46%) translateX(-15px) scaleX(1.22) scaleY(1.18); }
  75%  { transform: translateY(-39%) translateX(-11px) scaleX(0.96) scaleY(0.97); }
  100% { transform: translateY(-40%) translateX(-12px) scaleX(1) scaleY(1); }
}

.p3-shadow-tri.pop {
  animation: p3-shadow-pop 0.28s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
}
```

---

## 📊 Data Structures

### ITEMS Array Structure

```javascript
{
  id: "unique-id",              // Unique Identifier
  label: "DISPLAY NAME",        // ชื่อแสดงผล
  page: "route-name",           // Route Path
  fontSize: 80,                 // ขนาดตัวอักษร (px)
  offsetX: 0,                   // ระยะห่างแนวนอน (px)
  offsetY: 0,                   // ระยะห่างแนวตั้ง (px)
  skew: -6,                     // มุมเอียง X (deg)
  skewY: 10,                    // มุมเอียง Y (deg)
  
  // สำหรับ Socials
  handle: "@username",          // Handle/Username
  href: "https://...",          // URL ลิงก์
  icon: "🎮",                   // Emoji Icon
  barIcon: icon1,               // Icon Image
  bars: 1,                      // จำนวน Info Bar
  newBars: [0],                 // ตำแหน่ง NEW Badge
  counts: ["56"],               // จำนวน Views
  links: ["url1", "url2"],      // ลิงก์ไปยังโพสต์
  stats: [                       // สถิติ
    { tag: "FOL", value: "1.2K", color: "#9147ff" },
    { tag: "VWR", value: "042", color: "#bf94ff" },
  ],
}
```

### ROLES Array Structure

```javascript
{
  text: "LEADER",                           // ชื่อบทบาท
  color: "#e8c100",                         // สีหลัก
  bg: "rgba(232,193,0,0.12)",              // สีพื้นหลัง
  border: "rgba(232,193,0,0.5)"            // สีขอบ
}
```

### REVEAL_CONTENT Array Structure

```javascript
{
  upper: [                                  // ข้อมูลบน (Array)
    "line 1",
    "line 2",
    "line 3"
  ],
  lower: "description text"                 // ข้อมูลล่าง (String)
}
```

---

## 🔄 Data Flow

### Navigation Flow

```
User Input (Keyboard/Mouse)
    ↓
Event Handler (onKey / onClick)
    ↓
State Update (setActive, setRevealed, etc.)
    ↓
Component Re-render
    ↓
Animation Trigger (Framer Motion)
    ↓
Page Transition
    ↓
New Component Render
```

### State Update Pattern

```javascript
// 1. ตรวจสอบเงื่อนไข
if (e.key === "ArrowUp") {
  // 2. อัพเดท State
  setActive(i => Math.max(0, i - 1))
}

// 3. useEffect ทำงาน
useEffect(() => {
  // 4. ทำการเปลี่ยนแปลง
}, [active])

// 5. Component Re-render
// 6. Animation เริ่มทำงาน
```

---

## 🎯 Performance Optimization

### Techniques Used

#### 1. **Lazy State Initialization**
```javascript
const [mounted, setMounted] = useState(false)
// ใช้ setTimeout เพื่อให้ Animation เริ่มหลังจาก Component โหลด
useEffect(() => {
  const t = setTimeout(() => setMounted(true), 60)
  return () => clearTimeout(t)
}, [])
```

#### 2. **Event Listener Cleanup**
```javascript
useEffect(() => {
  window.addEventListener("keydown", onKey)
  return () => window.removeEventListener("keydown", onKey)  // Cleanup
}, [])
```

#### 3. **Conditional Rendering**
```javascript
{revealed && (
  <div className="sc-reveal-panel">
    {/* แสดงเฉพาะเมื่อ revealed = true */}
  </div>
)}
```

#### 4. **CSS Optimization**
```css
/* ใช้ transform แทน top/left */
transform: translateX(0)  /* GPU Accelerated */

/* ใช้ will-change */
will-change: transform, opacity
```

---

## 🔗 Router Configuration

### Routes Setup (App.jsx)

```javascript
<Routes location={location} key={location.pathname}>
  <Route path="/" element={<PageTransition><MenuScreen /></PageTransition>} />
  <Route path="/about" element={<PageTransition variant="about"><AboutMe /></PageTransition>} />
  <Route path="/resume" element={<PageTransition><ResumePage src={main1} /></PageTransition>} />
  <Route path="/socials" element={<PageTransition variant="socials"><Socials /></PageTransition>} />
</Routes>
```

### Route Parameters

```javascript
// ส่ง Props ไปยัง Component
<ResumePage src={main1} />

// Component รับ Props
export default function ResumePage({ src }) {
  return <video src={src} autoPlay loop muted playsInline />
}
```

---

## 📝 Styling System

### CSS-in-JS (Inline Styles)

```javascript
<style>{`
  .p3-row {
    opacity: 0;
    transform: translateX(36px);
    transition: opacity 0.38s ease, transform 0.38s cubic-bezier(0.22,1,0.36,1);
  }
  .p3-row.mounted {
    opacity: 1 !important;
    transform: translateX(0) !important;
  }
`}</style>
```

### Dynamic Styling

```javascript
style={{
  fontSize: item.fontSize,
  transform: `skewX(${item.skew}deg) skewY(${item.skewY}deg)`,
  opacity: isActive ? 1 : 0.5,
}}
```

### Clip Path Shapes

```javascript
// Triangle
`polygon(0px 0px, ${w}px ${h * 0.5}px, 0px ${h}px)`

// Parallelogram
`polygon(0 0, 100% 0, calc(100% - 14px) 100%, 0 100%)`

// Circle
`circle(0 at 50% 50%)`
```

---

## 🎬 Video Handling

### Video Element

```javascript
<video 
  src={bgVideo}           // ไฟล์วิดีโอ
  autoPlay                // เล่นอัตโนมัติ
  loop                    // วนซ้ำ
  muted                   // ปิดเสียง
  playsInline             // เล่นแบบ Inline (Mobile)
/>
```

### Video Properties

```javascript
// Import
import bgVideo from "./assets/main1.mp4"

// ใช้
<video src={bgVideo} autoPlay loop muted playsInline />
```

---

## 🔍 Debugging Tips

### Console Logging

```javascript
// ตรวจสอบ State
console.log("Active:", active)
console.log("Mounted:", mounted)
console.log("Focus:", focus)

// ตรวจสอบ Event
console.log("Key Pressed:", e.key)
console.log("Location:", location.pathname)
```

### React DevTools

```javascript
// ติดตั้ง React DevTools Extension
// ตรวจสอบ Component Tree
// ดู Props และ State
// ติดตาม Re-renders
```

### Performance Profiling

```javascript
// ใช้ Chrome DevTools
// Performance Tab → Record
// ดู Frame Rate และ Animation Performance
```

---

## 📚 References

### Libraries Documentation

- [React Hooks](https://react.dev/reference/react)
- [React Router](https://reactrouter.com/)
- [Framer Motion](https://www.framer.com/motion/)
- [Vite](https://vitejs.dev/)

### CSS References

- [MDN CSS Transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
- [CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations)
- [Cubic Bezier](https://cubic-bezier.com/)

---

**Last Updated:** May 2026
**Version:** 1.0.0
