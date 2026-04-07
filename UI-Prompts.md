# UI-Prompts.md - 建筑机器人技术文章设计提示词

---

## 1. 整体视觉风格定义

### 设计风格
- **风格定位**: Trust & Authority + Minimal
- **关键词**: 专业可信、工业科技、数据驱动、精准严谨
- **适用场景**: 技术文档、B2B专业内容、数据密集型展示

### 配色方案（基于 PRD 定制）

| 角色 | 色值 | 用途 |
|------|------|------|
| **主色** | `#1E3A5F` | 标题、重点强调、图表主色 |
| **辅助色** | `#E67E22` | CTA按钮、数据高亮、关键指标 |
| **背景色** | `#FAFBFC` | 页面背景、卡片底色 |
| **文字主色** | `#2C3E50` | 正文、段落 |
| **文字次要** | `#64748B` | 说明文字、图表辅助文字 |
| **边框/分隔** | `#E2E8F0` | 卡片边框、分隔线 |
| **成功/正向** | `#10B981` | 正向数据、ROI提升 |
| **图表渐变** | `#1E3A5F → #3B82F6` | 图表渐变填充 |

### 字体规范

| 用途 | 字体 | 备选 |
|------|------|------|
| **标题** | Noto Sans SC | PingFang SC, Microsoft YaHei |
| **正文** | Noto Serif SC | Source Han Serif CN, SimSun |
| **代码/数据** | JetBrains Mono | SF Mono, Consolas |

### 字号层级

| 层级 | 大小 | 字重 | 行高 | 用途 |
|------|------|------|------|------|
| H1 | 42px | 700 | 1.3 | 文章主标题 |
| H2 | 32px | 600 | 1.4 | 章节标题 |
| H3 | 24px | 600 | 1.4 | 小节标题 |
| H4 | 20px | 500 | 1.5 | 图表标题 |
| Body | 16px | 400 | 1.8 | 正文 |
| Caption | 14px | 400 | 1.6 | 图表说明、注释 |
| Data | 14px | 500 | 1.4 | 数据标签 |

### 圆角与阴影

```css
/* 卡片圆角 */
--radius-card: 8px;
--radius-button: 6px;
--radius-tag: 4px;

/* 阴影层级 */
--shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
--shadow-md: 0 4px 6px rgba(0,0,0,0.07);
--shadow-lg: 0 10px 25px rgba(0,0,0,0.1);

/* 图表容器 */
--shadow-chart: 0 2px 8px rgba(30,58,95,0.08);
```

---

## 2. AI 图像提示词

### 2.1 文章封面图

**用途**: 文章顶部 Hero 区域背景

**Prompt**:
```
A futuristic construction site with robotic arms and autonomous machinery working on a modern building structure, aerial perspective, clean industrial aesthetic, blue and orange accent lighting, professional technical illustration style, high detail, 4K, architectural visualization, morning light, minimal dust, organized workspace
```

**风格参考**: 工业科技感、建筑可视化、专业插图

---

### 2.2 施工机器人分类全景图

**用途**: 第2章技术全景图解

**Prompt**:
```
Technical infographic showing construction robot categories, isometric view of different construction stages - bricklaying robot arm, welding robot, concrete 3D printer, rebar tying machine, painting drone, clean vector illustration style, blueprint aesthetic with grid background, color coded by function - blue for masonry, orange for welding, green for finishing, white background, technical manual style, professional engineering diagram
```

---

### 2.3 3D视觉技术原理图

**用途**: 第3.1节感知系统

**Prompt**:
```
Technical diagram of 3D vision systems for construction robots, showing three types: structured light, ToF (Time of Flight), and stereo vision, cross-section view of each sensor type, light rays and measurement principles illustrated, clean technical drawing style, blue primary color with orange highlights, white background, engineering textbook illustration, labeled components, professional schematic
```

---

### 2.4 砌筑机器人工作场景

**用途**: 第4.1节砌筑机器人案例

**Prompt**:
```
Construction Robotics SAM (Semi-Automated Mason) bricklaying robot in action on building site, robotic arm precisely placing bricks with mortar, modern construction environment, professional photography style, blue safety equipment accents, orange warning markers, clean organized workspace, daylight, technical precision, industrial aesthetic, high detail, documentary style
```

---

### 2.5 焊接机器人系统

**用途**: 第4.2节焊接机器人

**Prompt**:
```
Industrial welding robot arm working on steel structure in construction site, sparks flying with controlled precision, protective environment, blue-tinted steel with orange welding glow, clean industrial photography, modern facility, safety barriers visible, professional documentary style, high contrast, technical atmosphere
```

---

### 2.6 混凝土3D打印过程

**用途**: 第4.4节3D打印

**Prompt**:
```
Large-scale concrete 3D printer constructing a building wall layer by layer, gantry system with print nozzle depositing concrete material, construction site environment, technical visualization style, showing layer deposition process, blue machine structure with gray concrete, orange safety accents, clean professional illustration, architectural visualization, daytime
```

---

### 2.7 多机协作场景

**用途**: 第7章未来趋势

**Prompt**:
```
Futuristic construction site with multiple robots collaborating - drones surveying, ground robots carrying materials, robotic arms assembling, coordinated by AI system, bird's eye view, clean organized site, network connection visualization between machines, blue and orange color scheme, professional technical illustration, smart construction concept, 2030 vision
```

---

## 3. 关键组件设计规范

### 3.1 导航组件

**固定侧边栏导航**
```
- 位置: fixed, left: 0, top: 0, height: 100vh
- 宽度: 280px (desktop), 可折叠
- 背景: #FFFFFF with shadow-md
- 章节列表: 14px, 文字色 #64748B
- 当前章节: 文字色 #1E3A5F, 左侧 3px #E67E22 border
- 滚动进度条: 顶部 2px #E67E22
- 返回顶部: 圆形按钮, 48px, 右下角 fixed
```

**移动端导航**
```
- 汉堡菜单按钮: 44x44px touch target
- 全屏遮罩菜单: 从左侧滑入
- 章节列表: 垂直排列, 16px padding
- 关闭按钮: 右上角 X
```

### 3.2 文章卡片/内容区

**章节容器**
```
- 最大宽度: 800px (阅读舒适区)
- 水平居中: margin 0 auto
- 内边距: 60px 40px (desktop), 40px 20px (mobile)
- 背景: transparent
```

**引用块**
```
- 左边框: 4px solid #E67E22
- 背景: #F8FAFC
- 内边距: 20px 24px
- 字体: italic, #64748B
```

**数据标注框**
```
- 背景: linear-gradient(135deg, #1E3A5F 0%, #2D4A6F 100%)
- 圆角: 8px
- 内边距: 24px
- 文字: 白色
- 数字: 36px bold #E67E22
- 标签: 14px uppercase
```

### 3.3 图表容器

**ECharts 图表区**
```
- 容器背景: #FFFFFF
- 圆角: 8px
- 阴影: 0 2px 8px rgba(30,58,95,0.08)
- 内边距: 24px
- 标题: 18px #1E3A5F, margin-bottom 16px
- 高度: 400px (desktop), 300px (mobile)
```

**Canvas 动画区**
```
- 背景: #FAFBFC 或 #FFFFFF
- 圆角: 8px
- 边框: 1px solid #E2E8F0
- 控制按钮组: 底部居中, 播放/暂停/重置
- 按钮样式: 36px 圆形, #1E3A5F 背景, 白色图标
```

**SVG 信息图**
```
- 容器: 100% 宽度, 自适应高度
- 交互热区: cursor-pointer
- 悬停效果: opacity 0.8 → 1, scale 1 → 1.02
- 过渡: 200ms ease-out
```

### 3.4 ROI 计算器组件

**计算器面板**
```
- 背景: #FFFFFF
- 圆角: 12px
- 阴影: 0 10px 40px rgba(0,0,0,0.1)
- 内边距: 32px
- 最大宽度: 600px
```

**滑块控件**
```
- 轨道: 6px height, #E2E8F0 background
- 激活轨道: #E67E22
- 滑块: 20px circle, #FFFFFF border 2px #E67E22
- 数值显示: 滑块上方 tooltip
```

**结果展示**
```
- 回本周期: 48px #E67E22 bold
- 年节省: 32px #10B981
- 对比图表: 水平柱状图, 人工红色 #EF4444, 机器人蓝色 #1E3A5F
```

### 3.5 表格样式

**数据对比表**
```
- 表头: #1E3A5F background, white text, 14px uppercase
- 行交替: #FFFFFF, #F8FAFC
- 悬停行: #F1F5F9
- 边框: 1px solid #E2E8F0
- 内边距: 12px 16px
- 排序按钮: 表头右侧, 三角形图标
```

---

## 4. 响应式断点

| 断点 | 宽度 | 布局调整 |
|------|------|----------|
| **Desktop** | ≥1200px | 侧边栏固定 280px, 内容区 800px 居中, 图表全功能 |
| **Tablet** | 768px-1199px | 侧边栏收起为图标, 内容区自适应, 图表简化 |
| **Mobile** | <768px | 底部导航栏, 单列布局, 图表垂直堆叠, 触摸优化 |

### 移动端特殊处理

- **导航**: 底部固定 tab 栏，4-5 个主要章节入口
- **图表**: ECharts 启用 dataZoom，Canvas 支持触摸手势
- **字体**: H1 缩小至 32px，Body 保持 16px 最低
- **间距**: 章节间距从 60px 缩减至 40px

---

## 5. 动画与交互

### 5.1 页面级动画

**滚动触发显示**
```css
/* 使用 Intersection Observer */
.fade-in-up {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 400ms ease-out, transform 400ms ease-out;
}
.fade-in-up.visible {
  opacity: 1;
  transform: translateY(0);
}
```

**进度条动画**
```css
.progress-bar {
  width: 0;
  transition: width 100ms linear;
}
```

### 5.2 微交互

**悬停效果**
```css
/* 图表卡片 */
.chart-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(30,58,95,0.12);
  transition: all 200ms ease-out;
}

/* 按钮 */
.btn-primary:hover {
  background: #2D4A6F;
  transform: translateY(-1px);
}

/* 链接 */
a:hover {
  color: #E67E22;
}
```

**点击反馈**
```css
.interactive-element:active {
  transform: scale(0.98);
}
```

### 5.3 图表动画

**ECharts 动画配置**
```javascript
{
  animation: true,
  animationDuration: 1000,
  animationEasing: 'cubicOut'
}
```

**Canvas 动画控制**
- 播放/暂停: 标准媒体控制图标
- 重置: 返回起点状态
- 速度调节: 0.5x, 1x, 2x

### 5.4 无障碍支持

```css
/* 减少动画 */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}

/* 焦点可见 */
:focus-visible {
  outline: 2px solid #E67E22;
  outline-offset: 2px;
}
```

---

## 6. 图标规范

**图标库**: Lucide Icons (或 Heroicons)
**尺寸规范**:
- 导航图标: 20px
- 按钮图标: 16px
- 图表内图标: 12-14px
- 装饰图标: 24px

**常用图标映射**:
| 用途 | 图标名 |
|------|--------|
| 导航-引言 | FileText |
| 导航-技术 | Cpu |
| 导航-应用 | Settings |
| 导航-挑战 | AlertTriangle |
| 导航-ROI | TrendingUp |
| 导航-趋势 | Rocket |
| 播放 | Play |
| 暂停 | Pause |
| 重置 | RotateCcw |
| 计算器 | Calculator |
| 展开 | ChevronDown |
| 收起 | ChevronUp |

---

**UI 提示词文档已生成完毕。**

---
