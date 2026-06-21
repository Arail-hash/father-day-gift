# 父亲节数字化礼物网页 — 完整视觉设计规范

## 文档信息
- **项目类型**：单页 HTML 贺卡网页
- **风格定位**：温暖治愈 + 轻幽默
- **目标用户**：长辈（父亲），兼顾年轻子女分享场景
- **技术约束**：纯 CSS 绘制，零外部依赖（无图片/字体/库）
- **适配范围**：320px - 1920px，移动端优先

---

## 一、配色方案

### 1.1 色彩总览

| 色彩角色 | 色值 | 名称 | 用途 |
|---------|------|------|------|
| **主色** | `#3D5A80` | 雾霾蓝 | 主背景、大标题、按钮底色、卡片正面 |
| **辅色** | `#C2A87C` | 暖沙金 | 强调元素、按钮 hover、边框、高光、印章 |
| **辅助色-1** | `#4A4E69` | 炭灰紫 | 正文文字、次要背景、信封主体 |
| **辅助色-2** | `#F2E9E4` | 暖米白 | 内容背景、卡片背面、证书底色、阅读区 |
| **点缀色** | `#C75146` | 砖红 | 印章、强调按钮、刮刮乐涂层、彩蛋图标 |
| **中性色** | `#8D99AE` | 雾灰 | 分割线、次要文字、禁用态、阴影 |

### 1.2 色彩使用详规

#### 背景色分配
| 场景 | 色值 | 说明 |
|------|------|------|
| 页面整体背景 | `#3D5A80` | 雾霾蓝渐变到底部 `#4A4E69` |
| 内容板块背景 | `#F2E9E4` | 暖米白，承载文字内容 |
| 深色板块背景 | `#4A4E69` | 炭灰紫，用于对比板块 |
| 卡片正面 | `#3D5A80` | 雾霾蓝 |
| 卡片背面 | `#F2E9E4` | 暖米白 |
| 证书背景 | `#FFF8F0` | 极暖白，略高于纯米白 |
| 弹窗遮罩 | `rgba(74, 78, 105, 0.75)` | 炭灰紫 75% 不透明度 |

#### 文字色分配
| 场景 | 色值 | 说明 |
|------|------|------|
| 深色背景上的文字 | `#F2E9E4` | 暖米白 |
| 浅色背景上的主标题 | `#3D5A80` | 雾霾蓝 |
| 浅色背景上的正文 | `#4A4E69` | 炭灰紫 |
| 强调文字 | `#C2A87C` | 暖沙金 |
| 链接/可点击文字 | `#C75146` | 砖红 |

#### 按钮色分配
| 状态 | 背景色 | 文字色 | 说明 |
|------|--------|--------|------|
| 默认态 | `#C2A87C` | `#FFFFFF` | 暖沙金底白字 |
| Hover 态 | `#B09464` | `#FFFFFF` | 加深 10% |
| Active 态 | `#9A8055` | `#FFFFFF` | 加深 18% |
| 次要按钮（描边） | `transparent` | `#C2A87C` | 1px 暖沙金边框 |

---

## 二、排版规范

### 2.1 字体栈

```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Helvetica Neue", Helvetica, Arial, sans-serif;
```

> 全部使用系统字体，确保零加载、零依赖。优先调用系统自带中文字体。

### 2.2 字号规范

| 层级 | 桌面端字号 | 移动端字号 (320-430px) | 字重 | 字间距 | 用途 |
|------|-----------|----------------------|------|--------|------|
| 大标题 H1 | 42px | 28px | 700 | 2px | 板块主标题、开场标题 |
| 副标题 H2 | 28px | 22px | 600 | 1.5px | 卡片标题、章节名 |
| 小标题 H3 | 22px | 18px | 600 | 1px | 卡片内标题、证书抬头 |
| 正文 Body | 18px | 16px | 400 | 0.5px | 正文段落（最小 16px） |
| 辅助文字 Small | 14px | 13px | 400 | 0.3px | 注释、标签、时间戳 |
| 按钮文字 Button | 18px | 16px | 500 | 1px | 按钮内文字 |

### 2.3 行高与段落

```css
/* 大标题 */
line-height: 1.4;

/* 正文 */
line-height: 1.8;          /* 长辈阅读友好，宽松行高 */

/* 段落间距 */
p { margin-bottom: 1.5em; } /* 段落间 1.5 倍正文字号 */

/* 标题与正文间距 */
.title + .content { margin-top: 24px; }
```

### 2.4 按钮尺寸规范

```css
/* 主按钮 */
.btn-primary {
  min-width: 160px;
  min-height: 48px;          /* ≥ 44×44 触控友好 */
  padding: 12px 32px;
  border-radius: 28px;        /* 胶囊形 */
  font-size: 18px;
}

/* 小按钮 */
.btn-small {
  min-width: 120px;
  min-height: 44px;
  padding: 10px 24px;
  border-radius: 24px;
}

/* 图标按钮（彩蛋区） */
.btn-icon {
  width: 56px;
  height: 56px;
  border-radius: 50%;
}
```

### 2.5 布局间距规范

```css
/* 板块内边距 */
.section {
  padding: 64px 24px;         /* 桌面端 */
}

/* 内容最大宽度 */
.container {
  max-width: 720px;           /* 内容区不越界，长辈阅读舒适 */
  margin: 0 auto;
}

/* 卡片间距 */
.card-grid {
  gap: 24px;                  /* 卡片间 24px */
}

/* 元素组间距 */
.stack > * + * {
  margin-top: 16px;
}

/* 板块间间距 */
.section + .section {
  margin-top: 0;              /* 单页连续滚动，无额外间距 */
}
```

### 2.6 移动端适配方案 (320px - 430px)

```css
/* 根字号微调 */
@media (max-width: 430px) {
  :root {
    font-size: 15px;          /* 微调基础字号 */
  }

  .section {
    padding: 40px 16px;       /* 减少横向内边距 */
  }

  .container {
    max-width: 100%;
  }

  /* 卡片纵向堆叠 */
  .card-grid {
    flex-direction: column;
    align-items: center;
    gap: 20px;
  }

  /* 证书缩小适配 */
  .certificate {
    width: 100%;
    padding: 24px 16px;
  }

  /* 刮刮乐区域堆叠 */
  .scratch-grid {
    flex-direction: column;
    gap: 16px;
  }
}

/* 超小屏 320px */
@media (max-width: 359px) {
  :root {
    font-size: 14px;
  }

  .btn-primary {
    min-width: 140px;
    padding: 10px 24px;
    font-size: 16px;
  }
}
```

---

## 三、各板块视觉规范

---

### 板块 0：拆信封开场（Hero Section）

#### 布局结构
- 全屏单一视口：`100vw × 100vh`
- 信封绝对居中：`position: fixed; inset: 0; display: flex; align-items: center; justify-content: center;`
- 信封在按钮上方，垂直居中偏上约 10%

#### 配色
| 元素 | 色值 |
|------|------|
| 背景 | `#3D5A80`（雾霾蓝）渐变至 `#4A4E69` |
| 信封主体 | `#4A4E69`（炭灰紫） |
| 信封翻盖 | `#3D5A80`（雾霾蓝） |
| 信封装饰线 | `#C2A87C`（暖沙金） |
| 按钮 | `#C2A87C` 背景，`#FFFFFF` 文字 |
| 引导文字 | `#F2E9E4`（暖米白） |

#### 信封尺寸
```css
.envelope-wrapper {
  width: 280px;
  height: 180px;
}

/* 移动端 */
@media (max-width: 430px) {
  .envelope-wrapper {
    width: 220px;
    height: 140px;
  }
}
```

#### 按钮位置
- 位于信封下方，间距 `48px`
- 按钮下方 16px 处有一行小字提示

#### 间距参数
```css
.envelope-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 48px;
}

.hint-text {
  margin-top: 16px;
  font-size: 14px;
  color: #F2E9E4;
  opacity: 0.7;
}
```

---

### 板块 1：时光走廊

#### 布局结构
- 全宽板块，内容居中
- 垂直排列：大标题 → 正文段落 → 向下按钮
- 文字区域最大宽度 `640px`

#### 配色
| 元素 | 色值 |
|------|------|
| 背景 | `#F2E9E4`（暖米白） |
| 主标题 | `#3D5A80`（雾霾蓝） |
| 正文 | `#4A4E69`（炭灰紫） |
| 向下按钮 | `#C2A87C`（暖沙金） |
| 装饰分隔线 | `#8D99AE`（雾灰） |

#### 间距参数
```css
.time-corridor {
  min-height: 100vh;          /* 至少一屏高 */
  padding: 80px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.time-corridor h1 {
  margin-bottom: 32px;
}

.time-corridor p {
  max-width: 560px;
  margin-bottom: 48px;
}

.scroll-btn {
  margin-top: 24px;
}
```

#### 特殊样式
- 标题下方有一条装饰线：宽 `60px`，高 `2px`，色 `#C2A87C`，居中
- 正文段落首行缩进 `2em`

---

### 板块 2：老爸超能力图鉴

#### 布局结构
- 背景色 `#3D5A80`（雾霾蓝）
- 顶部板块标题居中
- 3 张卡片横向排列，`flex-direction: row; justify-content: center;`
- 移动端纵向堆叠，`flex-direction: column;`

#### 卡片尺寸
```css
/* 桌面端 */
.power-card {
  width: 200px;
  height: 280px;
  border-radius: 16px;
}

/* 移动端 */
@media (max-width: 430px) {
  .power-card {
    width: 160px;
    height: 220px;
    border-radius: 12px;
  }
}
```

#### 配色
| 元素 | 色值 |
|------|------|
| 板块背景 | `#3D5A80`（雾霾蓝） |
| 板块标题 | `#F2E9E4`（暖米白） |
| 卡片正面背景 | `#4A4E69`（炭灰紫） |
| 卡片正面文字 | `#F2E9E4`（暖米白） |
| 卡片正面图标 | `#C2A87C`（暖沙金） |
| 卡片背面背景 | `#F2E9E4`（暖米白） |
| 卡片背面文字 | `#4A4E69`（炭灰紫） |
| 卡片背面标题 | `#3D5A80`（雾霾蓝） |

#### 卡片样式
```css
.power-card {
  perspective: 1000px;        /* 3D 翻转透视 */
  cursor: pointer;
}

.power-card-inner {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  border-radius: 16px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}

.power-card-front,
.power-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.power-card-front {
  background: #4A4E69;
  color: #F2E9E4;
}

.power-card-back {
  background: #F2E9E4;
  color: #4A4E69;
  transform: rotateY(180deg);
}

/* 翻转状态 */
.power-card.flipped .power-card-inner {
  transform: rotateY(180deg);
}
```

#### 间距参数
```css
.power-section {
  padding: 64px 24px;
}

.power-section h2 {
  text-align: center;
  margin-bottom: 48px;
}

.card-grid {
  display: flex;
  gap: 24px;
  justify-content: center;
  flex-wrap: wrap;
}
```

#### 卡片正面元素
- 上方：CSS 绘制图标（`64×64px` 区域），色 `#C2A87C`
- 下方：超能力名称，`font-size: 20px; font-weight: 600;`
- 图标与文字间距 `16px`

#### 卡片背面元素
- 上方：小标签 "超能力揭秘"，`font-size: 12px; color: #8D99AE;`
- 中部：描述文字，`font-size: 14px; line-height: 1.7; text-align: center;`
- 上下间距均匀分布

---

### 板块 3：时光刮刮乐

#### 布局结构
- 背景色 `#F2E9E4`（暖米白）
- 板块标题居中
- 3 个刮奖区域横向排列，移动端堆叠

#### 刮奖区域尺寸
```css
/* 桌面端 */
.scratch-area {
  width: 200px;
  height: 120px;
  border-radius: 12px;
}

/* 移动端 */
@media (max-width: 430px) {
  .scratch-area {
    width: 160px;
    height: 100px;
    border-radius: 10px;
  }
}
```

#### 配色
| 元素 | 色值 |
|------|------|
| 板块背景 | `#F2E9E4`（暖米白） |
| 板块标题 | `#3D5A80`（雾霾蓝） |
| 刮奖区域背景 | `#FFFFFF`（纯白） |
| 刮奖区域边框 | `#C2A87C`（暖沙金），`2px solid` |
| 涂层颜色 | `#8D99AE`（雾灰） |
| 涂层文字 | `#F2E9E4`（暖米白），"刮开看看" |
| 底层文字 | `#4A4E69`（炭灰紫） |

#### 刮奖区域样式
```css
.scratch-area {
  position: relative;
  width: 200px;
  height: 120px;
  border-radius: 12px;
  border: 2px solid #C2A87C;
  overflow: hidden;
  cursor: pointer;
  user-select: none;
}

/* 底层文字 */
.scratch-prize {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  font-weight: 600;
  color: #4A4E69;
  background: #FFFFFF;
}

/* 涂层覆盖层 */
.scratch-coating {
  position: absolute;
  inset: 0;
  background: #8D99AE;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  color: #F2E9E4;
  z-index: 2;
}
```

#### 间距参数
```css
.scratch-section {
  padding: 64px 24px;
}

.scratch-section h2 {
  text-align: center;
  margin-bottom: 16px;
}

.scratch-section .subtitle {
  text-align: center;
  margin-bottom: 48px;
  font-size: 16px;
  color: #8D99AE;
}

.scratch-grid {
  display: flex;
  gap: 24px;
  justify-content: center;
  flex-wrap: wrap;
}
```

---

### 板块 4：最佳老爸荣誉证书

#### 布局结构
- 背景色 `#3D5A80`（雾霾蓝）
- 证书居中显示
- 印章初始隐藏，滚动到视口后触发动画

#### 证书尺寸
```css
/* 桌面端 */
.certificate {
  width: 560px;
  padding: 48px 56px;
  border-radius: 8px;
}

/* 移动端 */
@media (max-width: 430px) {
  .certificate {
    width: 100%;
    max-width: 360px;
    padding: 32px 24px;
  }
}
```

#### 配色
| 元素 | 色值 |
|------|------|
| 板块背景 | `#3D5A80`（雾霾蓝） |
| 证书背景 | `#FFF8F0`（极暖白） |
| 证书边框 | `#C2A87C`（暖沙金） |
| 证书内边框 | `#C2A87C`（暖沙金），双线效果 |
| 证书标题 | `#C75146`（砖红） |
| 证书正文 | `#4A4E69`（炭灰紫） |
| 证书装饰花纹 | `#C2A87C`（暖沙金） |
| 印章颜色 | `#C75146`（砖红） |

#### 证书样式
```css
.certificate {
  background: #FFF8F0;
  border: 3px solid #C2A87C;
  border-radius: 8px;
  position: relative;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.25);
}

/* 内边框效果 */
.certificate::before {
  content: '';
  position: absolute;
  inset: 8px;
  border: 1px solid #C2A87C;
  border-radius: 4px;
  pointer-events: none;
}

/* 四角装饰 */
.certificate-corner {
  position: absolute;
  width: 24px;
  height: 24px;
  border: 2px solid #C2A87C;
}

.corner-tl { top: 12px; left: 12px; border-right: none; border-bottom: none; }
.corner-tr { top: 12px; right: 12px; border-left: none; border-bottom: none; }
.corner-bl { bottom: 12px; left: 12px; border-right: none; border-top: none; }
.corner-br { bottom: 12px; right: 12px; border-left: none; border-top: none; }
```

#### 证书内部排版
```css
.certificate-title {
  font-size: 28px;
  font-weight: 700;
  color: #C75146;
  text-align: center;
  letter-spacing: 4px;
  margin-bottom: 32px;
}

.certificate-body {
  font-size: 18px;
  line-height: 2;
  color: #4A4E69;
  text-align: center;
}

.certificate-signature {
  margin-top: 40px;
  text-align: right;
  font-size: 16px;
  color: #4A4E69;
}
```

#### 印章容器定位
```css
.seal-container {
  position: absolute;
  bottom: 60px;
  right: 60px;
  width: 100px;
  height: 100px;
  z-index: 10;
}

/* 移动端 */
@media (max-width: 430px) {
  .seal-container {
    bottom: 40px;
    right: 30px;
    width: 80px;
    height: 80px;
  }
}
```

#### 间距参数
```css
.certificate-section {
  padding: 80px 24px;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

---

### 板块 5：结尾 + 彩蛋触发区

#### 布局结构
- 背景色 `#F2E9E4`（暖米白）
- 结尾文字居中
- 彩蛋图标固定定位在右下角

#### 配色
| 元素 | 色值 |
|------|------|
| 板块背景 | `#F2E9E4`（暖米白） |
| 结尾标题 | `#3D5A80`（雾霾蓝） |
| 结尾正文 | `#4A4E69`（炭灰紫） |
| 彩蛋图标背景 | `#C75146`（砖红） |
| 彩蛋图标 | `#F2E9E4`（暖米白） |
| 弹窗背景 | `#FFF8F0`（极暖白） |
| 弹窗遮罩 | `rgba(74, 78, 105, 0.75)` |

#### 彩蛋图标
```css
.easter-egg-btn {
  position: fixed;
  bottom: 24px;
  right: 24px;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: #C75146;
  color: #F2E9E4;
  border: none;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(199, 81, 70, 0.4);
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
}
```

#### 弹窗样式
```css
.dialog-overlay {
  position: fixed;
  inset: 0;
  background: rgba(74, 78, 105, 0.75);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 200;
}

.dialog-box {
  width: 320px;
  max-width: 90vw;
  padding: 32px;
  background: #FFF8F0;
  border-radius: 16px;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.2);
  text-align: center;
}

.dialog-box h3 {
  font-size: 22px;
  color: #3D5A80;
  margin-bottom: 16px;
}

.dialog-box p {
  font-size: 16px;
  color: #4A4E69;
  line-height: 1.7;
  margin-bottom: 24px;
}

.dialog-close-btn {
  min-width: 100px;
  min-height: 44px;
  padding: 10px 24px;
  background: #C2A87C;
  color: #FFFFFF;
  border: none;
  border-radius: 24px;
  font-size: 16px;
  cursor: pointer;
}
```

#### 间距参数
```css
.ending-section {
  min-height: 100vh;
  padding: 80px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.ending-section h2 {
  margin-bottom: 24px;
}

.ending-section p {
  max-width: 480px;
  margin-bottom: 16px;
}
```

---

## 四、动效规范

### 4.1 动画原则
- 所有动画时长控制在 `0.3s - 1s`
- 优先使用 `transform` 和 `opacity`，避免触发布局重排
- 缓动函数以 `ease-out` 为主，让动画收尾自然柔和
- 长辈友好：动画不闪烁、不眩晕、可预测

### 4.2 信封拆开动画

#### 阶段 1：按钮点击 → 信封封口翻开
```css
@keyframes envelopeOpen {
  0% {
    transform: rotateX(0deg);
    transform-origin: top center;
  }
  100% {
    transform: rotateX(180deg);
    transform-origin: top center;
  }
}

.envelope-flap {
  animation: envelopeOpen 0.4s ease-out forwards;
}
```

#### 阶段 2：信封整体向上滑出
```css
@keyframes envelopeSlideOut {
  0% {
    transform: translateY(0);
    opacity: 1;
  }
  100% {
    transform: translateY(-120vh);
    opacity: 0;
  }
}

.envelope-wrapper {
  animation: envelopeSlideOut 0.8s ease-in-out 0.3s forwards;
  /* 延迟 0.3s 等待封口翻开后整体滑出 */
}
```

#### 阶段 3：内容页淡入展开
```css
@keyframes contentFadeIn {
  0% {
    opacity: 0;
    transform: scale(0.95);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

.main-content {
  animation: contentFadeIn 0.6s ease-out 0.6s both;
  /* 延迟 0.6s，与信封滑出衔接 */
}
```

**总流程时序**：
| 时间 | 动作 |
|------|------|
| 0ms | 点击按钮 |
| 0ms | 信封翻盖翻开（0.4s） |
| 300ms | 信封整体向上滑出（0.8s） |
| 600ms | 内容页开始淡入（0.6s） |
| 1200ms | 信封完全离开视口，内容完全显示 |

### 4.3 卡片翻转动画

```css
.power-card-inner {
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.power-card.flipped .power-card-inner {
  transform: rotateY(180deg);
}
```

- **时长**：`0.6s`
- **缓动**：`cubic-bezier(0.4, 0, 0.2, 1)`（Material Design 标准缓动，自然流畅）
- **触发**：点击卡片切换 `.flipped` class
- **互斥**：同一时间只允许一张卡片处于翻转状态（点击新卡片时其他卡片恢复正面）

### 4.4 刮刮乐刮开反馈

#### 涂层刮除效果
```css
/* 涂层通过 clip-path 或透明度渐变模拟刮开效果 */
.scratch-coating {
  transition: opacity 0.15s ease-out;
}

.scratch-coating.scratched {
  opacity: 0;
  pointer-events: none;
}
```

#### 刮开完成反馈
```css
/* 全部刮开后底层闪烁一下 */
@keyframes prizeReveal {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

.scratch-prize.revealed {
  animation: prizeReveal 0.3s ease-out;
}
```

- 涂层消失过渡：`opacity 0.15s ease-out`
- 全部刮开后底层微弹：`0.3s ease-out`

### 4.5 证书盖章动画

#### 印章从天而降轨迹
```css
@keyframes sealDrop {
  0% {
    transform: translateY(-300px) rotate(-30deg) scale(1.5);
    opacity: 0;
  }
  60% {
    transform: translateY(10px) rotate(5deg) scale(0.95);
    opacity: 1;
  }
  80% {
    transform: translateY(-5px) rotate(-2deg) scale(1.02);
  }
  100% {
    transform: translateY(0) rotate(0deg) scale(1);
    opacity: 1;
  }
}

.seal {
  animation: sealDrop 0.8s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
  /* 弹性缓动，模拟盖章时的下压回弹 */
}
```

- **触发条件**：Intersection Observer 检测到证书进入视口中心 50% 时触发
- **时长**：`0.8s`
- **缓动**：`cubic-bezier(0.34, 1.56, 0.64, 1)`（弹性回弹，模拟盖章质感）
- **轨迹**：从上方 300px 处下落 → 微弹 → 归位
- **只播放一次**：动画结束后移除触发监听

#### 盖章时证书微震反馈
```css
@keyframes certificateShake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-2px); }
  75% { transform: translateX(2px); }
}

.certificate.stamped {
  animation: certificateShake 0.2s ease-out;
}
```

### 4.6 页面滚动过渡动画

#### 板块入场动画（逐板块淡入上浮）
```css
@keyframes sectionEnter {
  0% {
    opacity: 0;
    transform: translateY(40px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

.section {
  opacity: 0;                   /* 初始隐藏 */
  transform: translateY(40px);
}

.section.visible {
  animation: sectionEnter 0.6s ease-out forwards;
}
```

- **触发**：Intersection Observer，元素进入视口 20% 时触发
- **时长**：`0.6s`
- **缓动**：`ease-out`
- ** stagger **：无（长辈友好，不制造过多同时动效）

#### 平滑滚动
```css
html {
  scroll-behavior: smooth;
  scroll-snap-type: y proximity;   /* 可选：接近板块时轻吸附 */
}

.section {
  scroll-snap-align: start;
}
```

### 4.7 弹窗出现/消失动画

#### 弹窗出现
```css
@keyframes dialogIn {
  0% {
    opacity: 0;
    transform: scale(0.9) translateY(20px);
  }
  100% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.dialog-box {
  animation: dialogIn 0.3s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}
```

#### 弹窗消失
```css
@keyframes dialogOut {
  0% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
  100% {
    opacity: 0;
    transform: scale(0.95) translateY(10px);
  }
}

.dialog-box.closing {
  animation: dialogOut 0.2s ease-in forwards;
}
```

#### 遮罩淡入淡出
```css
.dialog-overlay {
  transition: opacity 0.3s ease-out;
}
```

- **弹窗出现**：`0.3s cubic-bezier(0.4, 0, 0.2, 1)`
- **弹窗消失**：`0.2s ease-in`
- **遮罩同步**：`opacity 0.3s ease-out`

### 4.8 彩蛋按钮微动效

```css
/* 悬浮时轻微放大 */
.easter-egg-btn {
  transition: transform 0.2s ease-out, box-shadow 0.2s ease-out;
}

.easter-egg-btn:hover {
  transform: scale(1.1);
  box-shadow: 0 6px 24px rgba(199, 81, 70, 0.5);
}

/* 脉冲呼吸吸引注意力 */
@keyframes eggPulse {
  0%, 100% {
    box-shadow: 0 4px 16px rgba(199, 81, 70, 0.4);
  }
  50% {
    box-shadow: 0 4px 24px rgba(199, 81, 70, 0.6);
  }
}

.easter-egg-btn {
  animation: eggPulse 2s ease-in-out infinite;
}
```

### 4.9 动画时序汇总表

| 动画 | 时长 | 缓动函数 | 触发方式 |
|------|------|----------|----------|
| 信封翻盖翻开 | 0.4s | ease-out | 点击按钮 |
| 信封向上滑出 | 0.8s | ease-in-out | 翻盖后自动 |
| 内容页淡入 | 0.6s | ease-out | 信封滑出后自动 |
| 卡片翻转 | 0.6s | cubic-bezier(0.4,0,0.2,1) | 点击卡片 |
| 涂层刮除 | 0.15s | ease-out | 触摸/鼠标滑动 |
| 奖品揭示弹跳 | 0.3s | ease-out | 刮完自动 |
| 印章下落 | 0.8s | cubic-bezier(0.34,1.56,0.64,1) | 滚动到视口 |
| 证书微震 | 0.2s | ease-out | 盖章时同步 |
| 板块入场 | 0.6s | ease-out | 滚动到视口 |
| 弹窗出现 | 0.3s | cubic-bezier(0.4,0,0.2,1) | 点击彩蛋 |
| 弹窗消失 | 0.2s | ease-in | 点击关闭 |
| 彩蛋呼吸 | 2s | ease-in-out | 无限循环 |

---

## 五、CSS 绘制方案

### 5.1 信封绘制

```css
.envelope-wrapper {
  width: 280px;
  height: 180px;
  position: relative;
}

/* 信封主体（底部矩形） */
.envelope-body {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 60%;
  background: #4A4E69;
  border-radius: 0 0 4px 4px;
}

/* 信封翻盖（上方三角形，可掀开） */
.envelope-flap {
  position: absolute;
  top: 0;
  width: 100%;
  height: 50%;
  background: #3D5A80;
  /* 使用 clip-path 绘制三角形 */
  clip-path: polygon(0 0, 50% 100%, 100% 0);
  transform-origin: top center;
  transition: transform 0.4s ease-out;
  z-index: 3;
}

/* 左侧内折角 */
.envelope-left {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 50%;
  height: 60%;
  background: #3D5A80;
  clip-path: polygon(0 0, 100% 0, 0 100%);
  z-index: 2;
}

/* 右侧内折角 */
.envelope-right {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 50%;
  height: 60%;
  background: #4A4E69;
  clip-path: polygon(0 0, 100% 0, 100% 100%);
  z-index: 2;
}

/* 底部内折角 */
.envelope-bottom {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 40%;
  background: #3D5A80;
  clip-path: polygon(0 0, 50% 100%, 100% 0);
  z-index: 1;
}

/* 信封内部信件（隐约可见） */
.envelope-letter {
  position: absolute;
  bottom: 10%;
  left: 10%;
  width: 80%;
  height: 80%;
  background: #F2E9E4;
  border-radius: 4px;
  z-index: 0;
}

/* 心形封缄（翻盖上的小装饰） */
.envelope-seal {
  position: absolute;
  top: 35%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 20px;
  height: 20px;
  background: #C75146;
  border-radius: 50%;
  z-index: 4;
}
```

**关键实现要点**：
- 使用 `clip-path: polygon()` 绘制三角形折角
- 翻盖使用 `transform-origin: top center` + `rotateX(180deg)` 实现掀开效果
- 信件层（letter）在 z-index 最底层，翻盖掀开后隐约可见

### 5.2 印章绘制

```css
.seal {
  width: 100px;
  height: 100px;
  position: relative;
}

/* 外圆环 */
.seal-outer {
  position: absolute;
  inset: 0;
  border: 4px solid #C75146;
  border-radius: 50%;
}

/* 内圆环 */
.seal-inner {
  position: absolute;
  inset: 8px;
  border: 2px solid #C75146;
  border-radius: 50%;
}

/* 中心五角星（使用 clip-path） */
.seal-star {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 36px;
  height: 36px;
  background: #C75146;
  clip-path: polygon(
    50% 0%,
    61% 35%,
    98% 35%,
    68% 57%,
    79% 91%,
    50% 70%,
    21% 91%,
    32% 57%,
    2% 35%,
    39% 35%
  );
}

/* 环形文字（使用 SVG textPath 或分段旋转文字） */
/* 纯 CSS 方案：将文字拆分成单字，分别旋转定位 */
.seal-text {
  position: absolute;
  inset: 0;
}

.seal-text span {
  position: absolute;
  left: 50%;
  top: 12px;
  transform-origin: center 38px;
  font-size: 10px;
  font-weight: 700;
  color: #C75146;
  letter-spacing: 2px;
}
```

**关键实现要点**：
- 双圆环结构模拟真实印章
- 五角星使用 `clip-path: polygon()` 精确绘制
- 环形文字可通过将文字拆分为单字并分别设置 `transform-origin` + `rotate()` 实现
- 为模拟做旧感，可叠加细微 `box-shadow: inset` 内阴影

### 5.3 卡片正反面切换

```css
/* 外层容器设置 3D 透视 */
.power-card {
  perspective: 1000px;
  width: 200px;
  height: 280px;
  cursor: pointer;
}

/* 内层容器承载双面 */
.power-card-inner {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;     /* 关键：保持 3D 空间 */
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

/* 正面 */
.power-card-front {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;       /* 关键：背面不可见 */
  -webkit-backface-visibility: hidden;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #4A4E69;
  color: #F2E9E4;
}

/* 反面 */
.power-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #F2E9E4;
  color: #4A4E69;
  transform: rotateY(180deg);        /* 关键：初始旋转 180° */
  padding: 20px;
}

/* 翻转状态 */
.power-card.flipped .power-card-inner {
  transform: rotateY(180deg);
}
```

**关键实现要点**：
- `perspective: 1000px` 在外层容器上建立 3D 透视
- `transform-style: preserve-3d` 在内层容器上保持 3D 空间关系
- `backface-visibility: hidden` 在正反面元素上隐藏背面，防止翻转时双面重叠
- 反面初始 `rotateY(180deg)`，翻转时整体再旋转 180°，实现正反面切换

### 5.4 CSS 图标绘制方案

#### 心形图标（彩蛋按钮）
```css
.icon-heart {
  width: 24px;
  height: 24px;
  position: relative;
}

.icon-heart::before,
.icon-heart::after {
  content: '';
  position: absolute;
  width: 13px;
  height: 20px;
  background: currentColor;
  border-radius: 13px 13px 0 0;
}

.icon-heart::before {
  left: 11px;
  transform: rotate(-45deg);
  transform-origin: 0 100%;
}

.icon-heart::after {
  left: 0;
  transform: rotate(45deg);
  transform-origin: 100% 100%;
}
```

#### 星星图标（超能力卡片）
```css
.icon-star {
  width: 48px;
  height: 48px;
  background: #C2A87C;
  clip-path: polygon(
    50% 0%, 61% 35%, 98% 35%,
    68% 57%, 79% 91%, 50% 70%,
    21% 91%, 32% 57%, 2% 35%, 39% 35%
  );
}
```

#### 向下箭头（滚动引导）
```css
.icon-arrow-down {
  width: 32px;
  height: 32px;
  position: relative;
}

.icon-arrow-down::after {
  content: '';
  position: absolute;
  top: 8px;
  left: 50%;
  width: 12px;
  height: 12px;
  border-right: 3px solid currentColor;
  border-bottom: 3px solid currentColor;
  transform: translateX(-50%) rotate(45deg);
}
```

#### 超能力图标（3 张卡片正面）

```css
/* 图标 1：工具/修理 - 扳手 */
.icon-wrench {
  width: 48px;
  height: 48px;
  position: relative;
}

.icon-wrench::before {
  content: '';
  position: absolute;
  top: 8px;
  left: 50%;
  width: 10px;
  height: 24px;
  background: #C2A87C;
  border-radius: 3px;
  transform: translateX(-50%) rotate(45deg);
}

/* 图标 2：时间/陪伴 - 时钟 */
.icon-clock {
  width: 48px;
  height: 48px;
  border: 4px solid #C2A87C;
  border-radius: 50%;
  position: relative;
}

.icon-clock::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 14px;
  height: 3px;
  background: #C2A87C;
  transform-origin: left center;
  transform: translateY(-50%);
}

.icon-clock::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 10px;
  height: 3px;
  background: #C2A87C;
  transform-origin: left center;
  transform: translateY(-50%) rotate(-90deg);
}

/* 图标 3：力量/守护 - 盾牌 */
.icon-shield {
  width: 48px;
  height: 52px;
  position: relative;
}

.icon-shield::before {
  content: '';
  position: absolute;
  inset: 0;
  background: transparent;
  border: 4px solid #C2A87C;
  border-radius: 0 0 24px 24px;
  border-top: none;
}

/* 或简化为盾牌形状 */
.icon-shield-alt {
  width: 44px;
  height: 48px;
  background: #C2A87C;
  clip-path: polygon(50% 0, 100% 15%, 100% 55%, 50% 100%, 0 55%, 0 15%);
}
```

#### 关闭图标（弹窗）
```css
.icon-close {
  width: 24px;
  height: 24px;
  position: relative;
}

.icon-close::before,
.icon-close::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 16px;
  height: 2px;
  background: currentColor;
}

.icon-close::before {
  transform: translate(-50%, -50%) rotate(45deg);
}

.icon-close::after {
  transform: translate(-50%, -50%) rotate(-45deg);
}
```

#### 奖章/证书图标
```css
.icon-medal {
  width: 40px;
  height: 48px;
  position: relative;
}

.icon-medal::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 24px;
  height: 24px;
  border: 3px solid #C2A87C;
  border-radius: 50%;
}

.icon-medal::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 12px solid transparent;
  border-right: 12px solid transparent;
  border-top: 20px solid #C2A87C;
}
```

---

## 六、响应式断点速查表

```css
/* 移动端（默认） */
/* 320px - 430px */

/* 小平板 */
@media (min-width: 431px) and (max-width: 768px) {
  .card-grid { gap: 20px; }
  .certificate { width: 480px; }
}

/* 平板 */
@media (min-width: 769px) and (max-width: 1024px) {
  .section { padding: 72px 40px; }
  .certificate { width: 520px; }
}

/* 桌面 */
@media (min-width: 1025px) {
  .section { padding: 80px 40px; }
  .container { max-width: 720px; }
}
```

| 断点 | 宽度范围 | 关键调整 |
|------|----------|----------|
| 超小屏 | 320-359px | 根字号 14px，按钮缩小 |
| 小屏 | 360-430px | 根字号 15px，卡片纵向堆叠 |
| 中屏 | 431-768px | 卡片可横向排列，间距略减 |
| 大屏 | 769-1024px | 标准布局，内边距增加 |
| 超大屏 | 1025px+ | 最大宽度限制，居中显示 |

---

## 七、Z-Index 层级管理

| 层级 | z-index | 元素 |
|------|---------|------|
| 页面内容 | 1-10 | 各板块内容 |
| 信封（开场） | 50 | 信封全屏覆盖层 |
| 固定按钮 | 100 | 彩蛋触发按钮 |
| 弹窗遮罩 | 200 | 弹窗底层遮罩 |
| 弹窗内容 | 201 | 弹窗对话框 |

---

## 八、无障碍设计要点

1. **触控目标**：所有可点击元素最小 `44×44px`
2. **色彩对比**：正文与背景对比度 ≥ 4.5:1
3. **动画减弱**：支持 `prefers-reduced-motion` 媒体查询
4. **焦点状态**：所有交互元素有清晰的 `:focus` 样式

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* 焦点样式 */
:focus-visible {
  outline: 3px solid #C2A87C;
  outline-offset: 2px;
}
```

---

*文档版本：v1.0*
*适用项目：父亲节数字化礼物单页贺卡*
*设计方向：温暖治愈 + 轻幽默 · 长辈友好*
