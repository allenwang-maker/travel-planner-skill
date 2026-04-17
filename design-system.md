# Design System — 旅行行程页面

## CSS 变量

```css
:root {
  /* 色彩 — 暖色调，地中海感 */
  --bg: #FAFAF8;           /* 页面背景：暖白 */
  --surface: #fff;          /* 卡片/容器背景 */
  --accent: #D97706;        /* 主强调色：琥珀 */
  --accent-light: #FEF3C7;  /* 强调色浅底 */
  --accent-dark: #92400E;   /* 强调色深字 */
  --text: #1C1917;          /* 主文字 */
  --text-s: #57534E;        /* 次要文字 */
  --text-t: #A8A29E;        /* 第三级文字 */
  --border: #E8E5E0;        /* 边框 */
  --green: #059669;
  --blue: #2563EB;
  --red: #DC2626;
  --radius: 14px;
  --radius-sm: 8px;
  --shadow: 0 1px 3px rgba(0,0,0,.06);
  --shadow-md: 0 4px 12px rgba(0,0,0,.08);
  --shadow-lg: 0 8px 30px rgba(0,0,0,.12);
  --font: 'Inter', system-ui, -apple-system, sans-serif;
  --serif: 'Playfair Display', Georgia, serif;
}
```

## 字体

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
```

- **Inter** — 正文、标签、描述、导航
- **Playfair Display** — 标题、Hero、Day 标题（serif 搭配 sans-serif 正文，层次感强）

## 核心组件

### 1. Hero Section
- 全屏 `min-height: 100vh`
- 背景图 + 渐变叠加（`opacity: .25` 让图不抢字）
- 标题用 `clamp()` 响应式字号

### 2. Day Navigation (Sticky)
```css
.day-nav {
  position: sticky; top: 0; z-index: 100;
  background: rgba(250,250,248,.88);
  backdrop-filter: blur(12px);
  padding: 6px 0;
}
.day-btn {
  /* 克制的样式 —— 不要用填充色做 active 状态 */
  border: none; background: transparent;
  font-size: 12px; color: var(--text-t);
  padding: 8px 14px;  /* 触摸友好 */
  -webkit-tap-highlight-color: transparent;
  touch-action: manipulation;  /* 消除 300ms 延迟 */
}
.day-btn.active {
  color: var(--text); font-weight: 600;
  background: rgba(0,0,0,.05);  /* 浅灰底，不用强调色 */
}
```

### 3. Timeline（时间轴）
- 左侧 2px 渐变线 `linear-gradient(accent-light, accent, accent-light)`
- 每个节点有圆点 `.tl-dot`，hover 时发光
- Badge 系统：walk(绿)、metro(蓝)、drive(黄)、ticket(红)、free(浅绿)、tip(紫)

### 4. Cards（卡片）
- 网格布局 `grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))`
- Hover: `translateY(-3px)` + shadow 升级
- 图片容器固定 `aspect-ratio` + `background` 占位色

### 5. Tip Box
```css
.tip-box {
  background: linear-gradient(135deg, #FFFBEB, #FEF3C7);
  border: 1px solid #FDE68A;
  border-radius: var(--radius);
}
```

### 6. Insider Tip（紫色提示）
```css
.insider {
  background: linear-gradient(135deg, #F5F3FF, #EDE9FE);
  border: 1px solid #DDD6FE;
  color: #4C1D95;
}
.insider::before { content: '💡 '; }
```

### 7. Booking Badges
```css
/* 共享基础样式 —— 这是一个真实踩过的坑 */
.booking-alert, .booking-ok {
  display: inline-flex; align-items: center;
  font-size: 11px; padding: 3px 10px;
  border-radius: 100px; font-weight: 600;
  white-space: nowrap; line-height: 1.3;
}
.booking-alert { background: #FEE2E2; color: #991B1B; }
.booking-ok { background: #D1FAE5; color: #065F46; }
```

### 8. Collapsible Sections
```css
.collapsible-body {
  max-height: 0; overflow: hidden;
  transition: max-height .4s cubic-bezier(.22,1,.36,1);
}
.collapsible-body.open { max-height: 2000px; }
```

### 9. Image Grid
- 默认 2 列，`.three` 变体 3 列
- 移动端：3列→2列→1列
- **必须** 设 `aspect-ratio: 4/3` + `background: #E8E5E0` 防布局偏移

### 10. Weather Bar
```css
.weather-bar {
  display: flex; gap: 16px; flex-wrap: wrap;
  padding: 16px 20px;
  background: var(--surface);
  border: 1px solid var(--border);
}
/* 移动端纵向堆叠 */
@media (max-width: 640px) {
  .weather-bar { flex-direction: column; }
}
```

## 动画

### Scroll-triggered Fade In
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) entry.target.classList.add('visible');
  });
}, { threshold: 0.08, rootMargin: '0px 0px -40px 0px' });

document.querySelectorAll('.day-section, .tl-item').forEach(el => observer.observe(el));
```

```css
.day-section, .tl-item {
  opacity: 0; transform: translateY(30px);
  transition: opacity .7s cubic-bezier(.22,1,.36,1),
              transform .7s cubic-bezier(.22,1,.36,1);
}
.visible { opacity: 1; transform: translateY(0); }
```

### Progress Bar
```javascript
window.addEventListener('scroll', () => {
  const pct = (window.scrollY / (document.documentElement.scrollHeight - window.innerHeight)) * 100;
  progressBar.style.width = pct + '%';
}, { passive: true });
```
