# 🎨 UI System Documentation - Persona 3 Portfolio

เอกสารนี้อธิบายระบบ UI ที่ใช้ในโปรเจ็ค รวมถึง Typography, Colors, Components, และ Layout

---

## 📑 สารบัญ

1. [Typography System](#-typography-system)
2. [Color Palette](#-color-palette)
3. [Layout System](#-layout-system)
4. [Component Library](#-component-library)
5. [Responsive Design](#-responsive-design)
6. [Animation & Effects](#-animation--effects)

---

## 🔤 Typography System

### Fonts ที่ใช้

#### 1. **Anton** - Heading Font
```css
font-family: 'Anton', sans-serif;
font-style: italic;
letter-spacing: 2px;
```

**ใช้ที่:**
- หัวข้อเมนูหลัก
- ชื่อ Portfolio
- Titles ใน Resume
- Labels ใน Socials

**ตัวอย่าง:**
```
ABOUT ME
RESUME
GITHUB LINK
```

---

#### 2. **Bebas Neue** - Display Font
```css
font-family: 'Bebas Neue', sans-serif;
font-size: 22-100px;
letter-spacing: 1-3px;
```

**ใช้ที่:**
- Navigation Labels
- Stats Tags
- Info Bar Text
- Footer Hints

**ตัวอย่าง:**
```
LB  RB  NAVIGATE
FOL  VWR  VIEWS
```

---

#### 3. **Barlow Condensed** - Body Font
```css
font-family: 'Barlow Condensed', sans-serif;
font-weight: 400, 700;
font-style: italic;
```

**ใช้ที่:**
- Body Text
- Descriptions
- Secondary Labels

---

#### 4. **Montserrat** - Detail Font
```css
font-family: 'Montserrat', sans-serif;
font-weight: 300;
font-size: 20-22px;
```

**ใช้ที่:**
- Reveal Panel Text
- Detail Information
- Descriptions

---

### Font Sizes

| ขนาด | ใช้ที่ | ตัวอย่าง |
|------|-------|---------|
| **108px** | Portfolio Name | "jade's persona" |
| **80-90px** | Menu Items | "ABOUT ME" |
| **56-70px** | Card Titles | "EDUCATION" |
| **42-50px** | Section Titles | "RESUME" |
| **28-36px** | Labels | "TWITCH" |
| **22-26px** | Stats | "1.2K" |
| **20px** | Body Text | Description |
| **13px** | Hints | "↑↓ NAVIGATE" |

---

### Font Weights

```css
/* Anton */
font-weight: 400  /* Normal */

/* Bebas Neue */
font-weight: 400  /* Normal */

/* Barlow Condensed */
font-weight: 400  /* Normal */
font-weight: 700  /* Bold */

/* Montserrat */
font-weight: 300  /* Light */
```

---

### Letter Spacing

```css
letter-spacing: 1px    /* Normal */
letter-spacing: 2px    /* Wide */
letter-spacing: 3px    /* Extra Wide */
letter-spacing: 4px    /* Very Wide */
```

---

## 🎨 Color Palette

### Primary Colors

| สี | Hex Code | ใช้ที่ | ตัวอย่าง |
|-----|----------|-------|---------|
| **Red** | `#c4001a` | Accent, Highlight | Stripe, Shadow |
| **Cyan** | `#3ce2ff` | Primary, Text | Labels, Highlights |
| **Blue** | `#0047FF` | Background | Transition, Overlay |
| **White** | `#ffffff` | Contrast, Fill | Highlights, Text |
| **Black** | `#000000` | Background, Text | Base, Shadows |

---

### Secondary Colors

#### Persona 3 Theme Colors

```css
/* Menu Colors */
#3ce2ff   /* Cyan - Active Text */
#6b0010   /* Dark Red - Active Background */
#ff2a2a   /* Bright Red - Highlight */
#00d9ff   /* Light Cyan - Hover */

/* Resume Colors */
#0047FF   /* Blue - Primary */
#8ef5ff   /* Light Cyan - Accent */
#d3fdff   /* Very Light Cyan - Highlight */
#d63232   /* Red - Shadow */

/* Socials Colors */
#9147ff   /* Twitch Purple */
#e1306c   /* Instagram Pink */
#00f2ea   /* TikTok Cyan */
#ff0050   /* TikTok Red */
```

---

### Color Usage by Component

#### P3Menu (หน้าเมนูหลัก)

```css
/* Text Colors */
.p3-label-dark {
  color: #3ce2ff;           /* Default */
}
.p3-row.active .p3-label-dark {
  color: #6b0010;           /* Active */
}
.p3-row:hover .p3-label-dark {
  color: #00d9ff;           /* Hover */
}

/* Highlight */
.p3-label-bright {
  color: #ff2a2a;           /* Bright Red */
}

/* Glow */
.p3-glow {
  background: radial-gradient(ellipse at center, rgba(255,100,180,0.35) 0%, transparent 70%);
}
```

#### AboutMe (หน้าข้อมูลส่วนตัว)

```css
/* Panel Colors */
.sc-reveal-panel {
  background: linear-gradient(180deg, rgba(255,255,255,0.98) 0%, rgba(243,246,252,0.98) 100%);
}

/* Upper Bar */
.sc-reveal-upper-bar {
  background: rgba(0, 0, 0, 0.92);
  color: #fff;
}

/* Lower Bar */
.sc-reveal-lower-bar {
  background: rgba(0, 0, 0, 0.92);
  color: #fff;
}

/* Red Accent */
.sc-reveal-panel::before {
  background: linear-gradient(180deg, #e03d31 0%, #eb3333 100%);
}
```

#### ResumePage (หน้า Resume)

```css
/* Card Background */
.resume-card {
  background: #10185f;      /* Dark Blue */
}
.resume-card-wrap.active .resume-card {
  background: #ffffff;      /* White */
  box-shadow: 10px 8px 0 #d63232;  /* Red Shadow */
}

/* Badge */
.resume-badge {
  background: #0b113d;      /* Very Dark Blue */
  border: 3px solid #9cf7ff; /* Light Cyan */
}

/* Title */
.resume-title {
  color: #a5f6ff;           /* Light Cyan */
}
.resume-card-wrap.active .resume-title {
  color: #000;              /* Black */
}

/* Detail Panel */
.resume-detail-panel {
  background: linear-gradient(180deg, rgba(15, 28, 105, 0.96) 0%, rgba(8, 16, 68, 0.97) 100%);
}
.resume-detail-top {
  background: linear-gradient(90deg, #8ef5ff 0%, #d3fdff 100%);
  color: #08153f;
}
```

#### Socials (หน้าโซเชียลมีเดีย)

```css
/* Bar Background */
.sc-bar {
  background: #111;        /* Dark Gray */
}
.sc-bar-outer.active .sc-bar {
  background: #ffffff;     /* White */
}

/* Red Underlay */
.sc-bar-red {
  background: #c4001a;     /* Red */
}

/* Stats Colors */
.sc-stat-tag {
  /* Twitch */
  color: #9147ff;
  border-color: #9147ff;
  
  /* Instagram */
  color: #e1306c;
  border-color: #e1306c;
  
  /* TikTok */
  color: #00f2ea;
  border-color: #00f2ea;
}
```

---

## 📐 Layout System

### Screen Layout

#### Full Screen Container

```css
#menu-screen {
  position: relative;
  width: 100vw;           /* Full Viewport Width */
  height: 100vh;          /* Full Viewport Height */
  overflow: hidden;       /* ซ่อน Scrollbar */
}
```

#### Video Background

```css
#menu-screen video {
  position: absolute;
  inset: 0;               /* top: 0, right: 0, bottom: 0, left: 0 */
  width: 100%;
  height: 100%;
  object-fit: cover;      /* ครอบคลุมพื้นที่ทั้งหมด */
}
```

---

### Grid & Flexbox

#### Menu Layout (P3Menu)

```css
.p3-menu {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0;                 /* ไม่มีระยะห่าง */
}

.p3-row {
  display: flex;
  align-items: center;
  justify-content: center;
}
```

#### Resume Layout (ResumePage)

```css
.resume-stack {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.resume-detail-top {
  display: grid;
  grid-template-columns: 70px 1fr auto;
  align-items: center;
  gap: 14px;
}

.resume-detail-row {
  display: grid;
  grid-template-columns: 50px 1fr auto;
  align-items: center;
  gap: 14px;
}
```

#### Socials Layout (Socials)

```css
.sc-root {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 6px;
}

.sc-bar-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
}

.sc-stats {
  display: flex;
  align-items: center;
  gap: 10px;
}
```

---

### Positioning

#### Absolute Positioning

```css
/* Menu Name Tag */
.p3-name-tag {
  position: absolute;
  top: 18px;
  left: 22px;
  z-index: 20;
}

/* Stripe */
.p3-stripe {
  position: absolute;
  right: 0;
  top: 0;
  bottom: 0;
  width: 5px;
  z-index: 10;
}

/* Right Navigation */
.sc-right-nav {
  position: fixed;
  top: 40px;
  right: 40px;
  z-index: 50;
}
```

#### Fixed Positioning

```css
/* Footer Hints */
.sc-footer {
  position: fixed;
  bottom: 20px;
  right: 28px;
  z-index: 50;
}

/* Info Bar */
.sc-info-bar-wrap {
  position: fixed;
  right: 0;
  left: 65%;
  height: 46px;
  z-index: 50;
}
```

---

### Z-Index Hierarchy

```
999 - Transition Overlays (PageTransition)
50  - Navigation & Hints (Fixed)
20  - Menu & Overlays
14  - Footer & Details
13  - Portraits & Panels
12  - Info Bars & Reveals
10  - Stripes & Backgrounds
6   - Root Content
3   - Characters & Highlights
2   - Fills & Shadows
1   - Bars & Bases
0   - Video Backgrounds
```

---

## 🧩 Component Library

### 1. Menu Item Component

```jsx
<div className="p3-row">
  <div className="p3-glow" />
  <div className="p3-skew-wrap">
    <div className="p3-shadow-tri" />
    <div className="p3-highlight" />
    <div className="p3-label-wrap">
      <span className="p3-label-base p3-label-dark">ABOUT ME</span>
      <span className="p3-label-base p3-label-bright">ABOUT ME</span>
    </div>
  </div>
</div>
```

**CSS Classes:**
- `.p3-row` - Container
- `.p3-glow` - Glow Effect
- `.p3-skew-wrap` - Skew Transform
- `.p3-shadow-tri` - Shadow Triangle
- `.p3-highlight` - White Highlight
- `.p3-label-wrap` - Text Wrapper
- `.p3-label-dark` - Default Text
- `.p3-label-bright` - Active Text

---

### 2. Bar Component (AboutMe/Socials)

```jsx
<div className="sc-bar-outer">
  <div className="sc-bar-red" />
  <div className="sc-bar">
    <img className="sc-char" src={char} alt="" />
    <div className="sc-bar-fill" />
    <div className="sc-bar-shade" />
    <div className="sc-bar-content">
      <div className="sc-role">LEADER</div>
      <div className="sc-main">
        <div className="sc-label">ABOUT ME</div>
      </div>
      <div className="sc-stats">
        <div className="sc-stat">
          <span className="sc-stat-tag">FOL</span>
          <span className="sc-stat-num">1.2K</span>
        </div>
      </div>
    </div>
  </div>
</div>
```

**CSS Classes:**
- `.sc-bar-outer` - Container
- `.sc-bar-red` - Red Underlay
- `.sc-bar` - Main Bar
- `.sc-char` - Character Image
- `.sc-bar-fill` - White Fill
- `.sc-bar-shade` - Shade Effect
- `.sc-bar-content` - Content Wrapper
- `.sc-role` - Role Label
- `.sc-label` - Main Label
- `.sc-stats` - Stats Container

---

### 3. Card Component (ResumePage)

```jsx
<div className="resume-card-wrap">
  <div className="resume-card">
    <div className="resume-badge">
      <div className="resume-badge-text">I</div>
    </div>
    <div className="resume-card-inner">
      <div className="resume-title">EDUCATION</div>
      <div className="resume-rank">
        <div className="resume-rank-label">RANK</div>
        <div className="resume-rank-number">3</div>
      </div>
    </div>
    <div className="resume-subtitle-bar">
      <div className="resume-subtitle">University / Coursework</div>
    </div>
  </div>
</div>
```

**CSS Classes:**
- `.resume-card-wrap` - Container
- `.resume-card` - Main Card
- `.resume-badge` - Badge
- `.resume-card-inner` - Content
- `.resume-title` - Title
- `.resume-rank` - Rank Section
- `.resume-subtitle-bar` - Subtitle Bar

---

### 4. Info Bar Component (Socials)

```jsx
<div className="sc-info-bar-wrap">
  <img className="sc-info-bar-new" src={newsign} alt="" />
  <div className="sc-info-bar">
    <img className="sc-info-bar-icon" src={icon} alt="" />
    <span className="sc-info-bar-text">twitch.tv/v...</span>
    <span className="sc-info-bar-box">VIEWS</span>
    <span className="sc-info-bar-count">56</span>
  </div>
</div>
```

**CSS Classes:**
- `.sc-info-bar-wrap` - Container
- `.sc-info-bar-new` - NEW Badge
- `.sc-info-bar` - Main Bar
- `.sc-info-bar-icon` - Icon
- `.sc-info-bar-text` - Text
- `.sc-info-bar-box` - Box Label
- `.sc-info-bar-count` - Count

---

### 5. Reveal Panel Component (AboutMe)

```jsx
<div className="sc-reveal-panel">
  <div className="sc-reveal-upper-bar">
    <div className="sc-reveal-upper-line">name moneybagg</div>
    <div className="sc-reveal-upper-line">age:23</div>
  </div>
  <div className="sc-reveal-lower-bar">major: computer science</div>
</div>
```

**CSS Classes:**
- `.sc-reveal-panel` - Container
- `.sc-reveal-upper-bar` - Upper Section
- `.sc-reveal-upper-line` - Line Item
- `.sc-reveal-lower-bar` - Lower Section

---

## 📱 Responsive Design

### Viewport Units

```css
/* Width */
width: 100vw;           /* Full Viewport Width */
width: 45vw;            /* 45% Viewport Width */
width: min(47vw, 720px); /* Min of 47vw or 720px */

/* Height */
height: 100vh;          /* Full Viewport Height */
height: 60vh;           /* 60% Viewport Height */

/* Positioning */
top: 40px;              /* Fixed Pixels */
left: 2.8vw;            /* Percentage of Viewport */
```

### Media Queries (ถ้ามี)

```css
/* ปัจจุบันไม่มี Media Queries */
/* ใช้ Viewport Units แทน */
```

### Scaling

```css
/* Scale Transform */
transform: scale(0.9);
transform-origin: top left;

/* Skew Transform */
transform: skewX(-8deg);
transform: skewY(10deg);

/* Rotate Transform */
transform: rotate(-30deg);
transform: rotate(18deg);
```

---

## ✨ Animation & Effects

### Clip Path Shapes

#### Triangle
```css
clip-path: polygon(0px 0px, ${w}px ${h * 0.5}px, 0px ${h}px);
```

#### Parallelogram
```css
clip-path: polygon(0 0, 100% 0, calc(100% - 14px) 100%, 0 100%);
```

#### Circle
```css
clip-path: circle(0 at 50% 50%);
```

#### Skewed Rectangle
```css
clip-path: polygon(0 0, 100% 0, calc(100% - 120px) 100%, 0 100%);
```

---

### Shadows & Glows

#### Box Shadow

```css
/* Soft Shadow */
box-shadow: 0 6px 24px rgba(0,0,0,0.65);

/* Colored Shadow */
box-shadow: 10px 8px 0 #d63232;

/* Inset Shadow */
box-shadow: inset 0 0 0 1px rgba(133, 244, 255, 0.16);

/* Multiple Shadows */
box-shadow: 
  inset 0 0 0 1px rgba(133, 244, 255, 0.16),
  16px 16px 0 rgba(0, 6, 30, 0.55);
```

#### Glow Effect

```css
.p3-glow {
  background: radial-gradient(ellipse at center, rgba(255,100,180,0.35) 0%, transparent 70%);
  filter: blur(18px);
}
```

#### Text Stroke

```css
color: #fff;
-webkit-text-stroke: 2px #000;
paint-order: stroke fill;
```

---

### Gradients

#### Linear Gradient

```css
/* Horizontal */
background: linear-gradient(90deg, #8ef5ff 0%, #d3fdff 100%);

/* Vertical */
background: linear-gradient(180deg, rgba(255,255,255,0.98) 0%, rgba(243,246,252,0.98) 100%);

/* Diagonal */
background: linear-gradient(135deg, rgba(133, 244, 255, 0.08) 0 15%, transparent 15% 100%);
```

#### Radial Gradient

```css
background: radial-gradient(ellipse at center, rgba(255,100,180,0.35) 0%, transparent 70%);
```

---

### Transitions

```css
/* Basic Transition */
transition: opacity 0.38s ease, transform 0.38s cubic-bezier(0.22,1,0.36,1);

/* Multiple Properties */
transition: 
  opacity 0.3s ease,
  transform 0.35s ease,
  background 0.22s ease;

/* Delayed Transition */
transition: opacity 0.4s ease 0.6s;
```

---

### Easing Functions

```css
/* Cubic Bezier */
cubic-bezier(0.22, 1, 0.36, 1)    /* Smooth Out */
cubic-bezier(0.76, 0, 0.24, 1)    /* Smooth In-Out */
cubic-bezier(0.34, 1.56, 0.64, 1) /* Bounce */

/* Predefined */
ease                               /* Default */
ease-in                            /* Slow Start */
ease-out                           /* Slow End */
ease-in-out                        /* Slow Start & End */
linear                             /* Constant Speed */
```

---

### Opacity & Visibility

```css
/* Opacity */
opacity: 0;                        /* Invisible */
opacity: 0.5;                      /* Semi-transparent */
opacity: 1;                        /* Visible */

/* Visibility */
visibility: hidden;                /* Hidden but takes space */
visibility: visible;               /* Visible */

/* Display */
display: none;                     /* Hidden, no space */
display: block;                    /* Visible */
```

---

## 🎯 Design Principles

### 1. **Persona 3 Aesthetic**
- ใช้สีแดง (#c4001a) เป็น Accent
- ใช้ฟอนต์ Anton และ Bebas Neue
- ใช้ Skew Transform สำหรับเอฟเฟกต์
- ใช้ Clip Path สำหรับรูปร่างเฉพาะ

### 2. **Visual Hierarchy**
- ใหญ่สุด: Portfolio Name (108px)
- ใหญ่: Menu Items (80-90px)
- กลาง: Section Titles (42-50px)
- เล็ก: Labels & Stats (22-28px)
- เล็กสุด: Hints (13px)

### 3. **Color Contrast**
- Text บน Dark Background: Light Colors (#3ce2ff, #ffffff)
- Text บน Light Background: Dark Colors (#000000, #08153f)
- Accent: Red (#c4001a) สำหรับ Highlights

### 4. **Spacing**
- ระยะห่างเล็ก: 4-6px
- ระยะห่างกลาง: 10-14px
- ระยะห่างใหญ่: 20-24px
- ระยะห่างพิเศษ: 40-50px

### 5. **Animation Timing**
- Fast: 0.2-0.3s (Hover Effects)
- Normal: 0.35-0.45s (Transitions)
- Slow: 0.5-0.6s (Page Transitions)
- Stagger: 50-80ms (Sequential Items)

---

## 📚 UI Component Checklist

- [x] Menu Items
- [x] Bars (AboutMe/Socials)
- [x] Cards (Resume)
- [x] Info Bars
- [x] Reveal Panels
- [x] Navigation Hints
- [x] Transitions
- [x] Animations
- [x] Shadows & Glows
- [x] Gradients

---

**Last Updated:** May 2026
**Version:** 1.0.0
