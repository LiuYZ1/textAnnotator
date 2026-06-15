# textAnnotator 完整中文文档

> 一个轻量级 JavaScript 文本标注库，支持对页面文本进行下划线（underline）、高亮（highlight）和删除线（strike）等视觉标注。标注样式通过可自定义的 SVG/图片模板系统实现，支持平铺、拉伸、组合等多种渲染方式。

---

## 目录

- [快速开始](#快速开始)
- [依赖与环境](#依赖与环境)
- [核心 API](#核心-api)
  - [构造函数](#构造函数)
  - [标注指定元素](#标注指定元素)
  - [标注用户选中文本](#标注用户选中文本)
  - [通过 data-annotate 属性自动标注](#通过-data-annotate-属性自动标注)
  - [移除标注](#移除标注)
  - [获取模板列表](#获取模板列表)
  - [设置标注选项](#设置标注选项)
  - [SVG 支持检测](#svg-支持检测)
- [内置模板](#内置模板)
- [模板系统详解](#模板系统详解)
  - [Template 类](#template-类)
  - [SvgTemplatePart（SVG 模板部件）](#svgtemplatepartsvg-模板部件)
  - [ImageTemplatePart（图片模板部件）](#imagetemplatepart图片模板部件)
  - [部件宽度模式（width）](#部件宽度模式width)
  - [渲染模式（drawMode）](#渲染模式drawmode)
  - [复合模板（多部件模板）](#复合模板多部件模板)
- [自定义模板](#自定义模板)
- [配置项（Options）](#配置项options)
- [CSS 类名与样式](#css-类名与样式)
- [定位策略（Positioner）](#定位策略positioner)
- [高级功能](#高级功能)
  - [同时标注多个元素](#同时标注多个元素)
  - [ElementAnnotationInfo 返回值](#elementannotationinfo-返回值)
  - [窗口自适应刷新](#窗口自适应刷新)
  - [Swag 模式（叠加装饰）](#swag-模式叠加装饰)
- [完整示例](#完整示例)

---

## 快速开始

```html
<!-- 1. 引入样式 -->
<link href="css/annotator.css" rel="stylesheet" type="text/css">

<!-- 2. 引入库（编译后的版本） -->
<script src="build/annotator.min.js"></script>

<!-- 3. 可选：引入额外模板（brush 画笔效果等） -->
<script src="js/AnnotatorExtra.js"></script>
```

```javascript
// 创建标注器实例
var annotator = new tvs.Annotator();

// 方式一：用 JS 标注指定元素
var el = document.getElementById('myText');
annotator.underline(el, 'squiggly', 'red');     // 波浪下划线
annotator.highlight(el, 'solid', 'yellow');      // 纯色高亮
annotator.strike(el, 'dashed', 'blue');          // 虚线删除线

// 方式二：通过 HTML 属性自动标注
annotator.annotateDocument();

// 方式三：标注用户选中的文本（需要 Rangy 库）
annotator.underlineSelected('solid', 'red');
```

---

## 依赖与环境

| 依赖 | 必需 | 说明 |
|------|------|------|
| **Google Closure Library** | 是（已编译进 `annotator.min.js`） | 库基于 Closure Library 构建，使用 `goog.provide/require` 模块化，最终编译为单文件 |
| **jQuery** | 否 | 仅 demo 中使用，库本身不依赖 jQuery |
| **Rangy** | 仅 `*Selected` 方法需要 | 用于获取和操作浏览器文本选区，若不使用选区标注功能则无需引入 |
| **Raphael** | 否 | demo 中加载但库本身不使用 |

### 浏览器兼容性

库使用 `document.implementation.hasFeature` 检测 SVG 支持。现代浏览器均支持 SVG。部分高级模板（如 `brush` 画笔效果）仅在 SVG 可用时注册。

---

## 核心 API

### 构造函数

```javascript
var annotator = new tvs.Annotator();
```

构造时内部自动创建三个独立的标注引擎实例：
- **underliner**（下划线）— 定位在文本底部
- **highlighter**（高亮）— 覆盖整个文本区域，默认透明度 0.45
- **striker**（删除线）— 定位在文本垂直居中位置

---

### 标注指定元素

对指定的 DOM 元素应用标注。`elems` 可以是单个元素或元素数组。

```javascript
annotator.underline(elems, type, color)    // 下划线
annotator.highlight(elems, type, color)    // 高亮
annotator.strike(elems, type, color)       // 删除线
```

**参数说明：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `elems` | `Element` 或 `Element[]` | 要标注的 DOM 元素（可以是数组，同时标注多个元素） |
| `type` | `string` | 模板名称，如 `'solid'`、`'squiggly'`、`'dashed'` 等 |
| `color` | `string` | 颜色值，支持任何 CSS 颜色格式（如 `'red'`、`'#ff0000'`、`'rgb(255,0,0)'`） |

**返回值：** `ElementAnnotationInfo[]` — 标注信息对象数组，可用于后续操作。

**示例：**

```javascript
var el = document.querySelector('.important-text');

// 单个元素
annotator.underline(el, 'squiggly', 'red');

// 多个元素
var elems = document.querySelectorAll('.keyword');
annotator.highlight(elems, 'solid', 'yellow');
```

---

### 标注用户选中文本

对用户当前在页面上选中的文本应用标注。**需要引入 Rangy 库**。

```javascript
annotator.underlineSelected(type, color)     // 对选中文本加下划线
annotator.highlightSelected(type, color)     // 对选中文本加高亮
annotator.strikeSelected(type, color)        // 对选中文本加删除线
```

**参数说明：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `type` | `string` | 模板名称 |
| `color` | `string` | 颜色值 |

**返回值：** `ElementAnnotationInfo[]`

**工作原理：**
1. 调用 `rangy.getSelection()` 获取当前选区
2. 通过 `rangy.createClassApplier('tvs-annotated-text')` 将选中文本包裹在带有 `tvs-annotated-text` 类的 `<span>` 中
3. 对这些 `<span>` 元素应用对应的标注方法

**示例：**

```html
<!-- 需要先引入 Rangy -->
<script src="rangy-core.js"></script>
<script src="rangy-classapplier.js"></script>
```

```javascript
// 用户选中一段文本后，点击按钮触发
document.getElementById('btn-highlight').onclick = function() {
    annotator.highlightSelected('solid', 'yellow');
};
```

---

### 通过 data-annotate 属性自动标注

在 HTML 中使用 `data-annotate` 属性声明标注，然后调用 `annotateDocument()` 自动处理。

```javascript
annotator.annotateDocument();
```

**data-annotate 属性格式：**

```
data-annotate="方法 模板 颜色"
```

- **方法**：`underline` | `highlight` | `strike`（仅这三种）
- **模板**：任何已注册的模板名称
- **颜色**：CSS 颜色值
- 三个参数用空格分隔，**必须恰好 3 个参数**

**示例：**

```html
<p>
    这段文本中
    <span data-annotate="underline squiggly red">有波浪红色下划线</span>，
    <span data-annotate="highlight solid yellow">有黄色高亮</span>，
    <span data-annotate="strike dashed blue">有蓝色虚线删除线</span>。
</p>

<script>
    var annotator = new tvs.Annotator();
    annotator.annotateDocument();
</script>
```

---

### 移除标注

```javascript
annotator.unannotateElement(el);
```

移除指定元素上的所有标注（下划线、高亮、删除线全部移除）。如果该元素是通过 `*Selected` 方法标注的（即由 Rangy 包裹的 `<span>`），还会自动解开 Rangy 创建的包裹。

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `el` | `Element` | 被标注的元素，或标注覆盖层元素（带有 `tvs-annotate-element` 类的元素也可以传入，内部会自动找到对应的被标注元素） |

**典型用法 — 点击已标注文本取消标注：**

```javascript
document.body.addEventListener('click', function(e) {
    if (e.target.classList.contains('tvs-annotated-text') ||
        e.target.classList.contains('tvs-annotate-element')) {
        annotator.unannotateElement(e.target);
    }
});
```

---

### 获取模板列表

```javascript
var templates = annotator.getTemplates();
// 返回: { squiggly: Template, solid: Template, dotted: Template, ... }
```

返回 `tvs.AnnotatorDictionary.svgTemplates` 对象的引用。可以直接遍历获取所有可用模板名：

```javascript
var templates = annotator.getTemplates();
for (var name in templates) {
    console.log(name); // squiggly, solid, dotted, dashed, double, combined, brush, ...
}
```

也可以通过静态方法获取：

```javascript
tvs.Annotator.getTemplates();
```

---

### 设置标注选项

分别为三种标注类型设置配置项。返回 `this`，支持链式调用。

```javascript
annotator.setUnderlineOptions({ height: 8, opacity: 1.0 });
annotator.setHighlightOptions({ opacity: 0.3 });
annotator.setStrikeOptions({ height: 3 });
```

详见 [配置项（Options）](#配置项options)。

---

### SVG 支持检测

```javascript
if (tvs.Annotator.isSvgSupported()) {
    // SVG 可用，可以使用 SVG 模板
}
```

静态方法，返回布尔值。`AnnotatorExtra.js` 中的 `brush` 和 `demo1` 模板仅在 SVG 支持时才会注册。

---

## 内置模板

库默认提供以下模板（定义在 `AnnotatorDictionary.js` 中）：

| 模板名 | 效果 | 说明 |
|--------|------|------|
| `solid` | ━━━━━ | 实线，连续圆头线段 |
| `squiggly` | &#12336;&#12336;&#12336; | 波浪线， zigzag 折线 |
| `dotted` | - - - - | 点线，短间隔虚线 |
| `dashed` | -- -- -- | 虚线，较长间隔 |
| `double` | ═════ | 双线，两条平行细线 |
| `combined` | ●━━━● | 组合模板：两端圆点 + 中间粗线 |

通过 `AnnotatorExtra.js` 额外加载的模板：

| 模板名 | 效果 | 说明 |
|--------|------|------|
| `brush` | 画笔笔触 | 手绘风格的不规则画笔效果（宽 350px 的复杂 SVG path），使用 `stretch` 模式拉伸适配 |
| `demo1` | 组合演示 | 多部件组合示例：左斜线 + 中间横线 + 右侧竖线 + 交叉斜线 |

---

## 模板系统详解

模板系统是 textAnnotator 的核心，允许你创建任意复杂的标注样式。

### Template 类

```javascript
new tvs.Template(parts)
```

**参数 `parts` 支持三种形式：**

| 传入类型 | 行为 |
|----------|------|
| `string` | 作为图片 URL，自动创建单个 `ImageTemplatePart`，宽度 `*`，模式 `repeat` |
| `TemplatePart` | 单个模板部件 |
| `TemplatePart[]` | 多个模板部件，组合成一个复合模板 |

```javascript
// 字符串 → 图片 URL
var t1 = new tvs.Template('images/my-underline.png');

// 单个 SVG 部件
var t2 = new tvs.Template(new tvs.SvgTemplatePart(...));

// 多个部件组合
var t3 = new tvs.Template([
    new tvs.SvgTemplatePart(...),  // 左端
    new tvs.SvgTemplatePart(...),  // 中间
    new tvs.SvgTemplatePart(...)   // 右端
]);
```

---

### SvgTemplatePart（SVG 模板部件）

```javascript
new tvs.SvgTemplatePart(svgContent, canvasWidth, canvasHeight, templWidth, drawMode)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `svgContent` | `string` | SVG 内容（不含外层 `<svg>` 标签），颜色用 `{0}` 占位符表示 |
| `canvasWidth` | `number` | SVG 画布宽度（像素） |
| `canvasHeight` | `number` | SVG 画布高度（像素） |
| `templWidth` | `string` | 该部件的宽度模式（见 [部件宽度模式](#部件宽度模式width)） |
| `drawMode` | `string` | 渲染模式，`'repeat'`（默认）或 `'stretch'`（见 [渲染模式](#渲染模式drawmode)） |

**关键细节：**
- SVG 内容中的 `{0}` 会在运行时替换为实际颜色值
- 内部自动包裹 `<svg>` 标签并 base64 编码为 data URI，作为 CSS 背景图或 `<img>` 使用
- `stretch` 模式下使用 CSS `transform: scaleX(...) scaleY(...)` 实现拉伸

**示例：**

```javascript
// 一条简单的红色实线
new tvs.SvgTemplatePart(
    '<line y2="3" x2="5" y1="3" x1="0" ' +
        'stroke-linecap="round" stroke-width="2" ' +
        'stroke="{0}" fill="none"/>',
    5,           // canvasWidth: 5px 宽的一个单元
    5,           // canvasHeight: 5px 高
    '*',         // 宽度：弹性填充
    'repeat'     // 平铺
);
```

---

### ImageTemplatePart（图片模板部件）

```javascript
new tvs.ImageTemplatePart(content, width, drawMode)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `content` | `string` | 图片 URL 或任意可用作背景图的内容，颜色占位符 `{0}` 可选 |
| `width` | `string` | 宽度模式 |
| `drawMode` | `string` | `'repeat'`（默认）或 `'stretch'` |

`ImageTemplatePart` 是 `SvgTemplatePart` 的父类。它直接使用 URL 作为背景图，不做 SVG 编码。

---

### 部件宽度模式（width）

每个模板部件的 `templWidth` 参数决定它在标注区域中占据的宽度：

| 值 | 说明 | 示例 |
|-----|------|------|
| `'*'` | **弹性宽度**。占据剩余空间。多个 `*` 部件均分剩余空间（按百分比分配） | 中间填充部分 |
| `'height'` | **等宽于高度**。宽度等于标注区域的高度（`minWidth = maxWidth = height`），形成正方形区域 | 两端装饰圆点 |
| `'swag'` | **叠加模式**。不占据自己的列，而是叠加到前一个部件上方。不能是第一个部件。详见 [Swag 模式](#swag-模式叠加装饰) | 叠加装饰 |
| `'swag N'` | 叠加模式 + 高度缩放因子。`N` 为数字，图片高度 = `rectHeight / N * 原始高度` | 调整叠加图片大小 |
| `'Npx'` | **固定像素宽度** | `'15px'` |
| 其他 CSS 值 | 直接设置为 `td.style.width`，如 `'auto'`、`'10%'` 等 | 自定义 |

---

### 渲染模式（drawMode）

| 模式 | 说明 |
|------|------|
| `'repeat'`（默认） | 将 SVG/图片作为 CSS `background-image`，`background-size: auto 100%`，浏览器自动平铺 |
| `'stretch'` | 创建 `<img>` 元素，通过 CSS `transform: scaleX(...) scaleY(...)` 拉伸到部件实际尺寸 |

**repeat 模式**适合可以无缝平铺的图案（如波浪线、虚线）。
**stretch 模式**适合不可平铺的完整图案（如画笔笔触），会根据标注区域的实际宽高进行缩放。

---

### 复合模板（多部件模板）

复合模板由多个部件从左到右排列，生成一个 `<table>` 结构，每个部件对应一个 `<td>` 单元格。

```javascript
// 两端圆点 + 中间粗线的组合模板
new tvs.Template([
    new tvs.SvgTemplatePart(
        '<circle cx="5" cy="5" r="5" fill="{0}" />',
        10, 10, 'height', 'repeat'   // 左端圆点，宽=高
    ),
    new tvs.SvgTemplatePart(
        '<line y2="5" x2="10" y1="5" x1="0" stroke-linecap="round" stroke-width="5" stroke="{0}"/>',
        10, 10, 'auto', 'repeat'     // 中间线段
    ),
    new tvs.SvgTemplatePart(
        '<circle cx="5" cy="5" r="5" fill="{0}" />',
        10, 10, 'height', 'repeat'   // 右端圆点，宽=高
    )
]);
```

**宽度分配规则：**
- `*` 部件：均分 100%（若有 2 个 `*`，各占 50%；3 个则各占 33.3%）
- `height` 部件：宽度锁定为标注区域高度
- 固定值部件：使用指定宽度
- `swag` 部件：不占列宽，叠加在前一个部件上

---

## 自定义模板

向模板字典中添加新模板：

```javascript
// 添加自定义 SVG 模板
tvs.AnnotatorDictionary.svgTemplates['my-custom'] = new tvs.Template(
    new tvs.SvgTemplatePart(
        '<line y2="3" x2="4" y1="3" x1="0" ' +
            'stroke-dasharray="2, 2" ' +
            'stroke-width="2" stroke="{0}" fill="none"/>',
        4,        // canvasWidth
        5,        // canvasHeight
        '*',      // 弹性宽度
        'repeat'  // 平铺
    )
);

// 然后就可以使用
annotator.underline(el, 'my-custom', 'purple');
```

**添加图片 URL 模板：**

```javascript
tvs.AnnotatorDictionary.svgTemplates['image-style'] = new tvs.Template(
    'images/my-decoration.png'  // 字符串会被自动包装为 ImageTemplatePart
);
```

**添加复合模板：**

```javascript
tvs.AnnotatorDictionary.svgTemplates['fancy'] = new tvs.Template([
    new tvs.SvgTemplatePart(
        '<polygon points="0,0 10,5 0,10" fill="{0}"/>',
        10, 10, 'height'       // 左端三角箭头
    ),
    new tvs.SvgTemplatePart(
        '<line y2="5" x2="10" y1="5" x1="0" stroke-width="3" stroke="{0}"/>',
        10, 10, '*', 'repeat'  // 中间线条
    ),
    new tvs.SvgTemplatePart(
        '<polygon points="0,0 10,5 0,10" fill="{0}"/>',
        10, 10, 'height'       // 右端三角箭头
    )
]);
```

> **提示：** 直接修改 `tvs.AnnotatorDictionary.svgTemplates` 对象即可。由于 `getTemplates()` 返回的是该对象的引用，新模板会立即可用。

---

## 配置项（Options）

通过 `setUnderlineOptions`、`setHighlightOptions`、`setStrikeOptions` 设置。

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `height` | `number` | `5` | 标注装饰区域的高度（像素）。对于下划线和删除线有效；高亮默认覆盖整个文本高度 |
| `opacity` | `number` | `0.9`（下划线/删除线）/ `0.45`（高亮） | 标注覆盖层的透明度 |

**示例：**

```javascript
// 加粗下划线
annotator.setUnderlineOptions({ height: 10, opacity: 1.0 });

// 半透明高亮
annotator.setHighlightOptions({ opacity: 0.3 });

// 细删除线
annotator.setStrikeOptions({ height: 2 });
```

配置项会被 `extend` 合并（不是覆盖），所以可以只设置部分选项：

```javascript
annotator.setUnderlineOptions({ height: 8 }); // opacity 保持不变
```

---

## CSS 类名与样式

库在运行时自动添加以下 CSS 类：

| 类名 | 添加到 | 说明 |
|------|--------|------|
| `tvs-annotate-element` | 标注覆盖层 `<div>` | 每个标注的视觉层，带有 `transition: width 0.5s` 动画、`pointer-events: none`（不拦截鼠标事件）、`overflow: hidden` |
| `tvs-wrap-div` | 覆盖层内的包裹 `<div>` | 包含实际的模板渲染内容 |
| `tvs-annotated-text` | Rangy 包裹的 `<span>` | 由 `*Selected` 方法创建，用于标识被选中标注的文本节点 |
| `tvs-underliner` | 被下划线标注的元素 | 可通过此 CSS 类选择器定位下划线标注的元素 |
| `tvs-highlighter` | 被高亮标注的元素 | 同上 |
| `tvs-striker` | 被删除线标注的元素 | 同上 |

**标注覆盖层的 DOM 结构：**

```
body
└── div.tvs-annotate-element          ← 绝对定位的覆盖层
    └── div.tvs-wrap-div              ← 内容包裹
        └── table                     ← 模板生成的表格
            └── tr
                ├── td                ← 第1个模板部件
                ├── td                ← 第2个模板部件
                └── ...
```

**可自定义的 CSS：**

```css
/* 修改标注动画速度 */
.tvs-annotate-element {
    transition: width 0.3s ease-in-out;
}

/* 标注层默认不响应鼠标事件，如需点击取消标注，需要在父元素上监听 */
```

---

## 定位策略（Positioner）

三种标注类型使用不同的垂直定位策略（由 `AnnotatorCore` 内部定义）：

| 标注类型 | 定位方式 | 说明 |
|----------|----------|------|
| **underline** | `top = elementRect.bottom - elementRect.height * 0.1` | 位于文本底部偏上 10% 处 |
| **highlight** | `top = elementRect.top`，`height = elementRect.height` | 完全覆盖文本区域 |
| **strike** | `top = elementRect.top + (elementRect.height - annotationHeight) / 2` | 垂直居中 |

所有定位都会自动加上页面滚动偏移量（`pageYOffset`），确保在滚动后位置正确。

---

## 高级功能

### 同时标注多个元素

传入元素数组，这些元素会被视为一组同时标注。它们在内部通过 `annotatedElements` 关联——移除其中一个元素的标注时，同组的其他元素标注也会被一并移除。

```javascript
var keywords = document.querySelectorAll('.keyword');
var infos = annotator.highlight(keywords, 'solid', 'yellow');
// infos 是 ElementAnnotationInfo 数组，每个对应一个元素
```

---

### ElementAnnotationInfo 返回值

`underline()`、`highlight()`、`strike()` 等方法返回 `ElementAnnotationInfo` 对象（或数组）。

**属性：**

| 属性 | 类型 | 说明 |
|------|------|------|
| `type` | `string` | 使用的模板名称 |
| `color` | `string` | 颜色值 |
| `annotationElements` | `Element[]` | 实际生成的标注覆盖层 DOM 元素数组（一个被标注元素可能因换行产生多个覆盖层） |
| `annotatedElement` | `Element` | 当前被标注的元素 |
| `annotatedElements` | `Element[]` | 同组一起标注的所有元素 |

**方法：**

| 方法 | 说明 |
|------|------|
| `remove()` | 移除该标注，从 DOM 中删除所有 `annotationElements`，清除元素上的标注信息 |

```javascript
var info = annotator.underline(el, 'solid', 'red')[0];

// 后续可以通过 info.remove() 移除
info.remove();
```

---

### 窗口自适应刷新

库内部使用 `goog.Throttle` 节流监听 `window.resize` 事件（50ms 间隔），窗口大小改变时自动重新计算所有标注的位置和尺寸。

**多行文本支持：** 库使用 `element.getClientRects()` 获取元素的多个矩形区域（换行文本会产生多个 rect），为每个 rect 分别创建标注覆盖层。当窗口缩放导致文本重新换行时，自动调整覆盖层数量。

---

### Swag 模式（叠加装饰）

`swag` 是一种特殊的宽度模式，允许模板部件**叠加**在前一个部件的上方，而不是占据自己的列。

```javascript
new tvs.Template([
    new tvs.SvgTemplatePart(
        '<line y2="3" x2="10" y1="3" x1="0" stroke-width="2" stroke="{0}"/>',
        10, 5, '*', 'repeat'       // 基础线段
    ),
    new tvs.SvgTemplatePart(
        '<circle cx="10" cy="10" r="8" fill="{0}"/>',
        20, 20, 'swag'             // 叠加在前一个部件上的圆点
    )
]);
```

**Swag 特性：**
- 不能是模板的第一个部件（会抛出 `Error`）
- 自身 `td` 设为 `display: none`，不占据表格列宽
- 创建一个 `<img>` 元素，定位在前一个 `td` 内部
- `img.style.left` = `(100 * partIndex / partsCount) + '%'`，水平位置按部件序号比例分布
- `'swag N'` 格式可以控制高度缩放：`img.height = rectHeight / N * originalHeight`

---

## 完整示例

### 示例 1：基础用法

```html
<!DOCTYPE html>
<html>
<head>
    <link href="textAnnotator/css/annotator.css" rel="stylesheet">
</head>
<body>
    <p id="content">这是一段需要标注的文本内容。</p>

    <script src="textAnnotator/build/annotator.min.js"></script>
    <script>
        var annotator = new tvs.Annotator();
        var el = document.getElementById('content');

        // 红色波浪下划线
        annotator.underline(el, 'squiggly', 'red');
    </script>
</body>
</html>
```

### 示例 2：data-annotate 属性

```html
<p>
    这是一个
    <span data-annotate="underline squiggly green">语法错误</span>
    的示例，还有
    <span data-annotate="highlight solid yellow">重要信息</span>
    需要标注。
</p>

<script>
    var annotator = new tvs.Annotator();
    annotator.annotateDocument();
</script>
```

### 示例 3：选中文本标注 + 点击取消

```html
<script src="rangy-core.js"></script>
<script src="rangy-classapplier.js"></script>
<script src="textAnnotator/build/annotator.min.js"></script>
<script>
    var annotator = new tvs.Annotator();

    // 按钮点击：标注选中文本
    document.getElementById('btn-underline').onclick = function() {
        annotator.underlineSelected('solid', 'red');
    };
    document.getElementById('btn-highlight').onclick = function() {
        annotator.highlightSelected('brush', 'green');
    };

    // 点击已标注文本：取消标注
    document.body.addEventListener('click', function(e) {
        if (e.target.classList.contains('tvs-annotated-text') ||
            e.target.classList.contains('tvs-annotate-element')) {
            annotator.unannotateElement(e.target);
        }
    });
</script>
```

### 示例 4：自定义模板 + 配置

```javascript
var annotator = new tvs.Annotator();

// 自定义：带箭头的下划线
tvs.AnnotatorDictionary.svgTemplates['arrow'] = new tvs.Template([
    new tvs.SvgTemplatePart(
        '<line y2="5" x2="10" y1="5" x1="0" stroke-width="2" stroke="{0}"/>',
        10, 10, '*', 'repeat'
    ),
    new tvs.SvgTemplatePart(
        '<polygon points="0,0 10,5 0,10" fill="{0}"/>',
        10, 10, '10px'
    )
]);

// 调整下划线高度
annotator.setUnderlineOptions({ height: 8 });

// 使用自定义模板
annotator.underline(document.querySelector('p'), 'arrow', '#e74c3c');
```

### 示例 5：动态遍历所有模板

```javascript
var annotator = new tvs.Annotator();
var templates = annotator.getTemplates();
var el = document.getElementById('demo');

var colors = ['red', 'blue', 'green', 'orange', 'purple'];
var i = 0;
for (var name in templates) {
    // 为每个模板创建一行演示
    var span = document.createElement('span');
    span.textContent = '模板: ' + name + '  ';
    span.style.display = 'block';
    span.style.margin = '10px 0';
    document.body.appendChild(span);

    annotator.underline(span, name, colors[i % colors.length]);
    i++;
}
```

---

## API 速查表

| 方法 | 说明 |
|------|------|
| `new tvs.Annotator()` | 创建标注器实例 |
| `annotator.underline(elems, type, color)` | 对元素加下划线 |
| `annotator.highlight(elems, type, color)` | 对元素加高亮 |
| `annotator.strike(elems, type, color)` | 对元素加删除线 |
| `annotator.underlineSelected(type, color)` | 对选中文本加下划线（需 Rangy） |
| `annotator.highlightSelected(type, color)` | 对选中文本加高亮（需 Rangy） |
| `annotator.strikeSelected(type, color)` | 对选中文本加删除线（需 Rangy） |
| `annotator.unannotateElement(el)` | 移除元素上的所有标注 |
| `annotator.annotateDocument()` | 处理页面中所有 `data-annotate` 属性 |
| `annotator.getTemplates()` | 获取所有可用模板 |
| `annotator.setUnderlineOptions(opts)` | 设置下划线配置（`height`、`opacity`） |
| `annotator.setHighlightOptions(opts)` | 设置高亮配置 |
| `annotator.setStrikeOptions(opts)` | 设置删除线配置 |
| `tvs.Annotator.getTemplates()` | 静态方法，获取模板字典 |
| `tvs.Annotator.isSvgSupported()` | 静态方法，检测 SVG 支持 |
| `new tvs.Template(parts)` | 创建模板 |
| `new tvs.SvgTemplatePart(svg, w, h, templW, mode)` | 创建 SVG 模板部件 |
| `new tvs.ImageTemplatePart(url, width, mode)` | 创建图片模板部件 |
| `tvs.AnnotatorDictionary.svgTemplates` | 模板字典对象，可直接读写 |
