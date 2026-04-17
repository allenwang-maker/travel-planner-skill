# Pitfalls & Fixes — 旅行页面踩坑记录

我们在实际制作巴塞罗那-西西里行程页面时遇到的所有问题和修复方案。每一条都是真实踩过的坑。

---

## 1. 滚动粘连（橡皮筋效果）

**症状：** 滑到新 section 时，页面会"粘"住，需要多滑几下才能继续。

**原因：** `html { scroll-behavior: smooth }` 是全局的。当 JS 监听 scroll 事件并调用 `scrollIntoView()` 让 nav 按钮居中时，浏览器也对这个水平滚动施加了 smooth，反过来触发新的 scroll 事件 → 死循环。

**修复：**
- ❌ 不要在 `html` 上设 `scroll-behavior: smooth`
- ✅ 只在用户主动点击 tab 时用 `scrollIntoView({ behavior: 'smooth' })`
- ✅ Nav 按钮居中用 `nav.scrollTo({ left: x, behavior: 'smooth' })`（只滚动 nav 容器，不触发页面 scroll）

---

## 2. 点击 Tab 后内容没对齐到顶部

**症状：** 点击 "DAY 4" tab，屏幕显示的是 DAY 3 尾巴 + DAY 4 开头的混合内容。

**原因（三层）：**
1. Section 有 80px 上内边距，滚到 section 顶部时实际看到的是上一天的内容
2. 图片未加载时位置偏了，加载后布局下移
3. JS 用 `getBoundingClientRect` 在图片加载前计算的坐标不准

**修复：**
- Section padding 从 80px 减到 20px
- 加 `scroll-margin-top: 48px`（让浏览器原生处理 nav 偏移）
- 所有图片容器加 `aspect-ratio` + `background` 占位色（防止 CLS）
- 用 `scrollIntoView({ block: 'start' })` 配合 `scroll-margin-top`（浏览器内核级处理，不受图片加载影响）

---

## 3. Tab 在手机上点不动

**症状：** 手机上点击 tab 没反应，要点好几次。

**原因：** 移动端浏览器有 300ms 双击缩放延迟，以及点击区域太小。

**修复：**
```css
.day-btn {
  -webkit-tap-highlight-color: transparent;
  touch-action: manipulation;  /* 关键：告诉浏览器不需要等双击 */
  padding: 8px 14px;           /* 最小触摸区域 */
}
```

---

## 4. Booking Badge 字体大小不一致

**症状：** "✅已预约 9:30" 的字体比旁边的 "门票 €35" 大很多。

**原因：** `.booking-ok` 只定义了 `background` 和 `color`，没有继承 `.booking-alert` 的 `font-size`、`padding`、`display` 等基础样式。浏览器回退到父元素默认字号。

**修复：** 把共享样式提到联合选择器：
```css
.booking-alert, .booking-ok {
  display: inline-flex; font-size: 11px; padding: 3px 10px;
  /* ...所有共享样式 */
}
.booking-alert { background: #FEE2E2; color: #991B1B; }
.booking-ok { background: #D1FAE5; color: #065F46; }
```

---

## 5. Badge 出现空白第二行

**症状：** 红色胶囊 "门票 ~€25" 里文字下方有一行空白。

**修复：** Badge 加 `white-space: nowrap` + `line-height: 1.3` + `display: inline-block`。

---

## 6. 天气信息太武断

**症状：** 写了"晴 15-24°C"，但没人能预测两周后的天气。

**修复：** 改为"往年均温 15-24°C"。只提供历史统计数据，不预测天气。日出日落时间可以写（天文数据是确定的）。

---

## 7. Unsplash 图片源不可用

**症状：** `source.unsplash.com` 返回 503。

**修复：** 该服务已废弃。改用 Wikipedia API：
```python
url = f"https://{lang}.wikipedia.org/w/api.php?action=query&titles={title}&prop=pageimages&format=json&pithumbsize=1200"
```
- 英文 Wikipedia 找不到就试当地语言版本
- 需要 `User-Agent` header

---

## 8. ORS Geocode 端点 404

**症状：** `https://api.openrouteservice.org/v2/geocode/search` 返回 404。

**原因：** Geocode 端点**不带 `/v2` 前缀**，Directions 端点才带。

**修复：**
```
Geocode:    https://api.openrouteservice.org/geocode/search?api_key=...
Directions: https://api.openrouteservice.org/v2/directions/foot-walking?api_key=...
```

---

## 9. 移动端表格挤成一坨

**症状：** 4 列的常用语表格在手机上完全不可读。

**修复：** 640px 以下把表格重排成卡片布局：
```css
@media (max-width: 640px) {
  .phrase-table thead { display: none; }
  .phrase-table tr {
    display: grid;
    grid-template-columns: auto 1fr;
    grid-template-rows: auto auto;
  }
}
```

---

## 10. GitHub Pages 缓存

**症状：** 推送了更新但用户看到的还是旧版。

**原因：** GitHub Pages 设 `cache-control: max-age=600`（10分钟）。

**应对：**
- 发给别人时加参数：`?t=v2`
- 或告诉他们 `Cmd+Shift+R` 强刷
- 新访客不受影响

---

## 11. 大文件单次生成超时

**症状：** 写一个 1000+ 行的 HTML 文件时 Claude 响应超时。

**修复：** 分段写入（4-5 段）：
```bash
cat > file.html << 'EOF'     # Part 1: CSS + Hero + Day 1-2
...
EOF
cat >> file.html << 'EOF'    # Part 2: Day 3-4
...
EOF
# ... 重复直到完成
```

---

## 12. 景点名字让人一头雾水

**症状：** 朋友看到 "La Pedrera" 不知道是什么。

**修复：** 统一格式 `当地语名 (中文)`：
- ✅ `La Pedrera (米拉之家)` — 到了当地直接搜 La Pedrera 就能导航
- ❌ `米拉之家` — 在 Google Maps 上搜不到
- ❌ `La Pedrera / Casa Milà` — 两个外文名更混乱

---

## Pre-flight Checklist

生成完毕后逐项检查：

- [ ] 所有图片容器有 `aspect-ratio` + `background` 占位色
- [ ] 所有 badge/tag 有 `white-space: nowrap`
- [ ] `html` 上**没有** `scroll-behavior: smooth`
- [ ] Day sections 有 `scroll-margin-top` 匹配 nav 高度
- [ ] Nav button 有 `touch-action: manipulation`
- [ ] `.booking-alert` 和 `.booking-ok` 共享基础样式
- [ ] 天气只写"往年均温"，不预测实际天气
- [ ] 步行超过 2.5km 的段落标记了替代交通
- [ ] 需预约景点有明显标注 + 预约链接
- [ ] 移动端 640px 下：表格→卡片、图片网格→单列
