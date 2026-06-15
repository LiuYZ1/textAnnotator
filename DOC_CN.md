# textAnnotator 完整中文文档

> 基于 SVG 的文本标注库，支持下划线 (underline)、高亮 (highlight)、删除线 (strike) 三种标注方式。
> 作者：neisbut | 许可证：MIT | 命名空间：`tvs.*`

---

## 目录

- [1. 快速开始](#1-快速开始)
- [2. 依赖项](#2-依赖项)
- [3. 引入方式](#3-引入方式)
- [4. 核心 API — tvs.Annotator](#4-核心-api--tvsannotator)
  - [4.1 构造函数](#41-构造函数)
  - [4.2 annotateDocument()](#42-annotatedocument)
  - [4.3 underline(elems, type, color)](#43-underlineelems-type-color)
  - [4.4 highlight(elems, type, color)](#44-highlightelems-type-color)
  - [4.5 strike(elems, type, color)](#45-strikeelems-type-color)
  - [4.6 unannotateElement(el)](#46-unannotateelement)
  - [4.7 underlineSelected / highlightSelected / strikeSelected](#47-选区标注-selected-系列方法)
  - [4.8 setUnderlineOptions / setHighlightOptions / setStrikeOptions](#48-设置选项-setoptions-系列方法)
  - [4.9 getTemplates()](#49-gettemplates)
  - [4.10 isSvgSupported()（静态方法）](#410-issvgsupported静态方法)
- [5. 配置项 — AnnotateOptions](#5-配置项--annotateoptions)
- [6. 内置模板一览](#6-内置模板一览)
- [7. 模板系统详解](#7-模板系统详解)
  - [7.1 tvs.Template](#71-tvstemplate)
  - [7.2 tvs.TemplatePart（抽象基类）](#72-tvstemplatepart抽象基类)
  - [7.3 tvs.ImageTemplatePart](#73-tvsimagetemplatepartcontent-width-drawmode)
  - [7.4 tvs.SvgTemplatePart](#74-tvssvgtemplatepart)
  - [7.5 宽度模式 (width)](#75-宽度模式-width)
  - [7.6 绘制模式 (drawMode)](#76-绘制模式-drawmode)
- [8. 自定义模板](#8-自定义模板)
  - [8.1 单部件模板](#81-单部件模板)
  - [8.2 复合模板（多部件）](#82-复合模板多部件)
  - [8.3 图片模板](#83-图片模板)
- [9. HTML 属性声明式用法](#9-html-属性声明式用法)
- [10. 选区标注（需要 Rangy）](#10-选区标注需要-rangy)
- [11. 定位器系统 — IPositioner](#11-定位器系统--ipositioner)
- [12. 标注信息对象 — ElementAnnotationInfo](#12-标注信息对象--elementannotationinfo)
- [13. CSS 文件说明](#13-css-文件说明)
- [14. 窗口缩放自适应](#14-窗口缩放自适应)
- [15. 多行文本处理原理](#15-多行文本处理原理)
- [16. 完整示例](#16-完整示例)
- [17. 构建与编译](#17-构建与编译)
- [18. 常见问题](#18-常见问题)

---

## 1. 快速开始

```html
<!-- 1. 引入 CSS -->
<link href="css/annotator.css" rel="stylesheet">

<!-- 2. 引入编译后的 JS -->
<script src="build/annotator.min.js"></script>

<!-- 3. （可选）引入额外模板（brush、demo1）-->
<script src="js/AnnotatorExtra.js"></script>
```

```javascript
// 创建标注器实例
var u = new tvs.Annotator();

// 对指定元素添加标注
u.underline(document.getElementById('myText'), 'squiggly', 'red');
```

---

## 2. 依赖项

| 依赖 | 用途 | 是否必须 |
|------|------|---------|
| jQuery 1.8+ | demo.html 中使用，库本身的核心逻辑不直接依赖 jQuery | 否（仅 demo 需要）|
| Google Closure Library | 源码中使用 `goog.*` 工具函数，编译后已内联打包 | 编译时需要，运行时已打包 |
| Rangy | 选区标注功能 (`*Selected` 方法) 需要 rangy-core 和 rangy-classapplier | 仅在使用选区标注时需要 |

使用编译后的 `build/annotator.min.js` 时，Closure Library 已被内联，**不需要额外引入**。

---

## 3. 引入方式

### 方式一：直接使用编译产物（推荐）

```html
<link href="css/annotator.css" rel="stylesheet">
<script src="build/annotator.min.js"></script>
<!-- 可选：额外模板 -->
<script src="js/AnnotatorExtra.js"></script>
```

### 方式二：使用源码（开发调试）

需要配合 Google Closure Library 和 plovr 构建工具。入口文件为 `annotator.js`，它 require 了三个模块：

```javascript
goog.require('tvs.AnnotatorCore');
goog.require('tvs.Annotator');
goog.require('tvs.AnnotatorDictionary');
```

---

## 4. 核心 API — tvs.Annotator

`tvs.Annotator` 是对外暴露的主要类，所有标注操作都通过它完成。

### 4.1 构造函数

```javascript
var annotator = new tvs.Annotator();
```

内部会创建三个独立的 `AnnotatorImpl` 实例：

| 实例 | 标识符 | 定位器 | 默认选项 |
|------|-------|--------|---------|
| `underliner_` | `'underliner'` | `underlinePositioner` | `{ height: 5, opacity: 0.9 }` |
| `highlighter_` | `'highlighter'` | `highlightPositioner` | `{ height: 5, opacity: 0.45 }` |
| `striker_` | `'striker'` | `strikePositioner` | `{ height: 5, opacity: 0.9 }` |

注意：高亮模式的默认透明度 (opacity) 为 `0.45`（半透明），下划线和删除线为 `0.9`。

---

### 4.2 annotateDocument()

```javascript
annotator.annotateDocument();
```

自动扫描页面中所有带 `data-annotate` 属性的元素，解析属性值并执行对应标注。

**属性格式**：`data-annotate="操作类型 模板名称 颜色"`

三个参数用**空格**分隔，缺一不可，否则会在控制台输出错误信息。

| 参数 | 可选值 | 说明 |
|------|--------|------|
| 操作类型 | `underline` / `highlight` / `strike` | 标注方式 |
| 模板名称 | 任意已注册的模板名 | 见[内置模板一览](#6-内置模板一览) |
| 颜色 | 任意 CSS 颜色值 | 如 `red`、`#ff0000`、`rgb(255,0,0)` |

**示例：**

```html
<span data-annotate="underline squiggly red">波浪下划线</span>
<span data-annotate="highlight brush green">笔刷高亮</span>
<span data-annotate="strike dashed blue">虚线删除线</span>
```

---

### 4.3 underline(elems, type, color)

对指定元素添加**下划线**标注。

```javascript
annotator.underline(element, 'solid', 'red');
annotator.underline([elem1, elem2], 'squiggly', '#00ff00');
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `elems` | `Element` 或 `Array.<Element>` | 要标注的 DOM 元素，支持单个或数组 |
| `type` | `string` | 模板名称，如 `'solid'`、`'squiggly'` 等 |
| `color` | `string` | 颜色值，支持任意 SVG/CSS 颜色格式 |

**返回值：** `Array.<tvs.ElementAnnotationInfo>` — 标注信息对象数组。

**定位方式：** 下划线显示在文本**下方**，具体位置为 `元素底部 - 元素高度 * 0.1`（略微覆盖文本底部）。

---

### 4.4 highlight(elems, type, color)

对指定元素添加**高亮**标注。

```javascript
annotator.highlight(element, 'brush', 'yellow');
```

参数与 `underline` 完全相同。

**定位方式：** 高亮覆盖整个元素区域，宽高与元素一致，默认透明度 `0.45`。

---

### 4.5 strike(elems, type, color)

对指定元素添加**删除线**标注。

```javascript
annotator.strike(element, 'dashed', 'blue');
```

参数与 `underline` 完全相同。

**定位方式：** 删除线显示在元素**垂直居中**位置，即 `top + (元素高度 - 标注高度) / 2`。

---

### 4.6 unannotateElement(el)

移除指定元素上的**所有标注**（包括下划线、高亮和删除线）。

```javascript
annotator.unannotateElement(someElement);
```

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `el` | `Element` | 要取消标注的 DOM 元素 |

此方法会：
1. 移除该元素上的下划线、高亮、删除线标注 DOM 元素
2. 如果是通过选区标注（`*Selected`）创建的，还会撤销 Rangy 的 class 包裹（`tvs-annotated-text`）

**注意：** 可以对标注覆盖层元素（`.tvs-annotate-element`）直接调用此方法，库会自动定位到它所标注的原始元素。

---

### 4.7 选区标注 (*Selected 系列方法)

这三个方法用于对用户当前**鼠标选中的文本**添加标注，需要引入 **Rangy** 库。

```javascript
annotator.underlineSelected(type, color);
annotator.highlightSelected(type, color);
annotator.strikeSelected(type, color);
```

**参数（比普通方法少一个 `elems`，因为元素从选区自动获取）：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `type` | `string` | 模板名称 |
| `color` | `string` | 颜色值 |

**返回值：** `Array.<tvs.ElementAnnotationInfo>`

**工作原理：**
1. 调用 `rangy.getSelection()` 获取当前选区
2. 使用 `rangy.createClassApplier('tvs-annotated-text')` 将选中的文本包裹在 `<span class="tvs-annotated-text">` 中
3. 对这些新创建的 span 元素执行标注
4. 如果 Rangy 未引入，会抛出 `Error('Rangy Framework is not found')`

**依赖引入：**

```html
<script src="https://cdn.rawgit.com/timdown/rangy/master/lib/rangy-core.js"></script>
<script src="https://cdn.rawgit.com/timdown/rangy/master/lib/rangy-classapplier.js"></script>
```

---

### 4.8 设置选项 (setOptions 系列方法)

支持链式调用，用于覆盖各类标注器的默认选项。

```javascript
annotator.setUnderlineOptions({ height: 8, opacity: 1.0 });
annotator.setHighlightOptions({ opacity: 0.3 });
annotator.setStrikeOptions({ height: 3 });
```

| 方法 | 作用 |
|------|------|
| `setUnderlineOptions(options)` | 设置下划线选项 |
| `setHighlightOptions(options)` | 设置高亮选项 |
| `setStrikeOptions(options)` | 设置删除线选项 |

**返回值：** `tvs.Annotator`（支持链式调用）

选项详情见 [第 5 节](#5-配置项--annotateoptions)。

---

### 4.9 getTemplates()

获取当前注册的所有模板字典。

```javascript
var templates = annotator.getTemplates();
// 也可以通过静态方法调用
var templates = tvs.Annotator.getTemplates();
```

**返回值：** `Object.<string, tvs.Template>` — 键为模板名，值为 Template 对象。

返回的实际上就是 `tvs.AnnotatorDictionary.svgTemplates` 的引用，因此可以直接向其中添加自定义模板。

---

### 4.10 isSvgSupported()（静态方法）

检测当前浏览器是否支持 SVG。

```javascript
if (tvs.Annotator.isSvgSupported()) {
    // 支持 SVG，可以正常使用
}
```

**返回值：** `boolean`

内部检测方式：`document.implementation.hasFeature('http://www.w3.org/TR/SVG11/feature#BasicStructure', '1.1')`

---

## 5. 配置项 — AnnotateOptions

```javascript
/**
 * @typedef {{
 *     height: (number|undefined),
 *     opacity: (number|undefined)
 * }}
 */
```

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `height` | `number` | `5` | 标注的高度（像素）。对下划线和删除线直接决定线条粗细；对高亮模式此值被定位器忽略，高亮始终使用元素自身高度 |
| `opacity` | `number` | 下划线/删除线: `0.9`，高亮: `0.45` | 标注覆盖层的透明度，0 为完全透明，1 为完全不透明 |

**使用示例：**

```javascript
var u = new tvs.Annotator();

// 设置更粗的下划线
u.setUnderlineOptions({ height: 10 });

// 设置更透明的高亮
u.setHighlightOptions({ opacity: 0.2 });

// 链式调用
u.setUnderlineOptions({ height: 8 })
 .setStrikeOptions({ height: 3, opacity: 0.7 });
```

---

## 6. 内置模板一览

### 基础模板（AnnotatorDictionary.js，始终可用）

| 模板名 | 效果 | 宽度模式 | 绘制模式 | 说明 |
|--------|------|---------|---------|------|
| `squiggly` | 波浪线 | `*` (自适应) | `repeat` | 锯齿形波浪线，20x20 画布 |
| `solid` | 实线 | `*` | `repeat` | 普通实线，5x5 画布 |
| `dotted` | 点线 | `*` | `repeat` | 点状虚线（间距 2px），4x5 画布 |
| `dashed` | 虚线 | `*` | `repeat` | 短划线虚线（线段 4px，间隔 2px），6x5 画布 |
| `double` | 双线 | `*` | `repeat` | 两条平行细线，5x5 画布 |
| `combined` | 组合 | 混合 | `repeat` | 复合模板：圆点 + 实线 + 圆点（三部件组合）|

### 扩展模板（AnnotatorExtra.js，需额外引入，需 SVG 支持）

| 模板名 | 效果 | 宽度模式 | 绘制模式 | 说明 |
|--------|------|---------|---------|------|
| `brush` | 手绘笔刷 | `*` | `stretch` | 手写风格笔触，350x70 画布，整体拉伸 |
| `demo1` | 演示组合 | 混合 | 混合 | 四部件复合模板，演示不同宽度和绘制模式的组合 |

### `combined` 模板结构详解

`combined` 是一个三部件复合模板，展示了如何将多个 SVG 片段组合：

```
[ 圆点(height宽) ] + [ 实线(*宽,自动填充) ] + [ 圆点(height宽) ]
```

- 左右两端各一个圆形（宽度 = 标注高度）
- 中间为实线填充（宽度自动分配剩余空间）

### `demo1` 模板结构详解

`demo1` 是一个四部件复合模板，演示了多种宽度模式和绘制模式的混合使用：

```
[ 斜线(height宽) ] + [ 横线(*宽,repeat) ] + [ 竖线(15px固定宽) ] + [ 反斜线(*宽,stretch) ]
```

- 部件 1：左斜线，宽度 = 标注高度
- 部件 2：横线，自适应宽度，重复绘制
- 部件 3：竖线，固定 15px 宽度
- 部件 4：右斜线，自适应宽度，拉伸绘制

---

## 7. 模板系统详解

模板系统是 textAnnotator 的核心，它决定了标注的视觉效果。

### 架构层级

```
tvs.Template                        # 模板容器
  └── tvs.TemplatePart[]            # 一个或多个模板部件
        ├── tvs.ImageTemplatePart   # 图片/CSS背景部件（基类）
        └── tvs.SvgTemplatePart     # SVG 部件（继承自 ImageTemplatePart）
```

---

### 7.1 tvs.Template

模板容器类，封装一个或多个 `TemplatePart`。

**构造函数：**

```javascript
new tvs.Template(parts)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `parts` | `string` / `tvs.TemplatePart` / `Array.<tvs.TemplatePart>` | 模板部件 |

**参数类型处理：**
- 传入 `string`：自动创建一个 `ImageTemplatePart(str, '*', 'repeat')`
- 传入单个 `TemplatePart`：包装为单元素数组
- 传入 `TemplatePart` 数组：直接使用

**方法：**

| 方法 | 返回值 | 说明 |
|------|--------|------|
| `getParts()` | `Array.<tvs.TemplatePart>` | 获取所有模板部件 |

---

### 7.2 tvs.TemplatePart（抽象基类）

所有模板部件的抽象基类，定义了两个抽象方法：

| 方法 | 说明 |
|------|------|
| `applyToElement(element, prevElement, annotationRect, partIndex, partsCount, color, starCost)` | 将模板部件应用到 DOM 元素（td）上 |
| `resizeElement(element, rect)` | 窗口缩放时调整元素尺寸 |

---

### 7.3 tvs.ImageTemplatePart(content, width, drawMode)

基于 CSS 背景图像的模板部件。`SvgTemplatePart` 继承自此类。

**构造函数：**

```javascript
new tvs.ImageTemplatePart(content, width, drawMode)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `content` | `string` | 图片 URL 或内容字符串，支持 `{0}` 占位符代表颜色 |
| `width` | `string` | 宽度模式，见[宽度模式](#75-宽度模式-width) |
| `drawMode` | `string` | 绘制模式，默认 `'repeat'`，见[绘制模式](#76-绘制模式-drawmode) |

**关键方法：**

| 方法 | 说明 |
|------|------|
| `getBackground(color)` | 返回将 `{0}` 替换为颜色后的内容字符串 |
| `getCssBackground(color)` | 返回 `url("...")` 格式的 CSS 背景值 |

---

### 7.4 tvs.SvgTemplatePart

基于 SVG 的模板部件，继承自 `ImageTemplatePart`。这是最常用的模板部件类型。

**构造函数：**

```javascript
new tvs.SvgTemplatePart(svgContent, canvasWidth, canvasHeight, templWidth, drawMode)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `svgContent` | `string` | SVG 图形内容（不含外层 `<svg>` 标签），使用 `{0}` 占位符代表颜色 |
| `canvasWidth` | `number` | SVG 画布宽度（像素） |
| `canvasHeight` | `number` | SVG 画布高度（像素） |
| `templWidth` | `string` | 宽度模式 |
| `drawMode` | `string` | 绘制模式，默认 `'repeat'` |

**工作原理：**
1. 将 `svgContent` 包裹到完整的 SVG 标签中：`<svg width="..." height="..." xmlns="..."><g>内容</g></svg>`
2. 调用 `getBackground(color)` 时，先替换颜色占位符，再将整个 SVG 编码为 Base64 Data URI：`data:image/svg+xml;base64,...`
3. 在 `stretch` 模式下，通过 CSS `transform: scaleX() scaleY()` 拉伸到目标尺寸

**颜色占位符 `{0}`：** 在 SVG 内容中，`{0}` 会被替换为调用方法时传入的颜色值。例如 `stroke="{0}"` 在调用 `underline(el, 'solid', 'red')` 时变为 `stroke="red"`。

---

### 7.5 宽度模式 (width)

宽度模式决定了模板部件在复合模板中如何分配水平空间。

| 模式 | 说明 |
|------|------|
| `'*'` | **自适应宽度**（类似 CSS flex-grow）。所有 `*` 部件平分剩余空间。例如有 2 个 `*` 部件，各占 50%。这是最常用的模式 |
| `'height'` | **等高宽度**。部件宽度固定为标注高度值（正方形），适合绘制圆点等需要等比的图形 |
| `'swag'` | **叠加模式**。此部件不独占列，而是将图片叠加到**前一个部件**的 td 中。不能作为第一个部件使用（会抛出异常）。支持通过第二个参数指定缩放比例，格式为 `'swag 缩放系数'` |
| `'auto'` | 等同于 CSS 默认的 `auto` 宽度 |
| `'15px'` 等 | **固定宽度**。直接设置为对应的 CSS 值。数字会自动加 `px` 后缀 |

**`*` 模式的分配算法：** 统计所有部件中 `*` 的数量，将 100% 平均分配。例如 3 个部件中有 2 个是 `*`，则每个 `*` 部件分到 50%。

---

### 7.6 绘制模式 (drawMode)

绘制模式决定了 SVG 图形如何填充目标区域。

| 模式 | 说明 |
|------|------|
| `'repeat'` | **重复平铺**（默认值）。SVG 图形作为 CSS background-image 重复平铺，`background-size: auto 100%` 确保纵向铺满。适合小尺寸连续图案（如波浪线、虚线） |
| `'stretch'` | **拉伸填充**。SVG 图形通过 CSS `transform: scaleX() scaleY()` 缩放到完全覆盖目标区域。适合不规则的手绘图案（如 brush 模板）。拉伸基于 `transform-origin: 0 0`（左上角） |

**技术细节：**
- `repeat` 模式将 SVG Base64 设为 `td` 的 `backgroundImage`
- `stretch` 模式在 `td` 内创建 `<img>` 元素，通过 `setTimeout` 延迟 10ms 后计算实际尺寸并设置 `transform`

---

## 8. 自定义模板

### 8.1 单部件模板

最简单的自定义模板，只包含一个 SVG 图形：

```javascript
// 添加一个自定义虚线模板
tvs.AnnotatorDictionary.svgTemplates['my-dotted'] = new tvs.Template(
    new tvs.SvgTemplatePart(
        // SVG 内容，{0} 是颜色占位符
        '<line y2="3" x2="4" y1="3" x1="0" ' +
            'stroke-dasharray="2, 2" ' +
            'stroke-width="2" stroke="{0}" fill="none"/>',
        4,        // canvasWidth: SVG 画布宽度
        5,        // canvasHeight: SVG 画布高度
        '*',      // width: 自适应宽度
        'repeat'  // drawMode: 重复平铺
    )
);

// 使用自定义模板
annotator.underline(element, 'my-dotted', 'red');
```

**SVG 内容编写要点：**
- 不需要写 `<svg>` 外层标签，只写内部图形元素
- 使用 `{0}` 作为颜色占位符（在 `stroke`、`fill` 等属性中）
- 画布尺寸应该刚好包含图形内容
- 对于 `repeat` 模式，画布宽度就是重复单元的宽度

### 8.2 复合模板（多部件）

将多个部件组合成一个模板，每个部件渲染为 HTML table 中的一个 `<td>`：

```javascript
// 创建一个左圆点 + 中间线条 + 右圆点的组合模板
tvs.AnnotatorDictionary.svgTemplates['fancy'] = new tvs.Template([
    // 部件1: 左侧圆点，宽度等于高度
    new tvs.SvgTemplatePart(
        '<circle cx="5" cy="5" r="5" fill="{0}" />',
        10, 10, 'height', 'repeat'
    ),
    // 部件2: 中间线条，自适应宽度
    new tvs.SvgTemplatePart(
        '<line y2="5" x2="10" y1="5" x1="0" ' +
            'stroke-width="3" stroke="{0}"/>',
        10, 10, '*', 'repeat'
    ),
    // 部件3: 右侧圆点
    new tvs.SvgTemplatePart(
        '<circle cx="5" cy="5" r="5" fill="{0}" />',
        10, 10, 'height', 'repeat'
    )
]);
```

**复合模板的 DOM 结构：**

```
<div class="tvs-annotate-element">  <!-- 外层容器，absolute 定位 -->
  <div class="tvs-wrap-div">        <!-- 内层容器 -->
    <table>                          <!-- 表格布局 -->
      <tr>
        <td>[部件1 的 SVG 背景]</td>
        <td>[部件2 的 SVG 背景]</td>
        <td>[部件3 的 SVG 背景]</td>
      </tr>
    </table>
  </div>
</div>
```

### 8.3 图片模板

除了 SVG，也可以使用普通图片 URL（通过基类 `ImageTemplatePart`）：

```javascript
// 使用图片 URL 作为模板
tvs.AnnotatorDictionary.svgTemplates['image-line'] = new tvs.Template(
    new tvs.ImageTemplatePart(
        'path/to/line-pattern.png',  // 图片路径
        '*',                          // 宽度模式
        'repeat'                      // 绘制模式
    )
);
```

也可以直接传入字符串，`Template` 构造函数会自动包装为 `ImageTemplatePart('...', '*', 'repeat')`：

```javascript
tvs.AnnotatorDictionary.svgTemplates['simple'] = new tvs.Template(
    'path/to/pattern.png'
);
```

---

## 9. HTML 属性声明式用法

这是最简洁的使用方式，适合在 HTML 中直接标记需要标注的文本。

**步骤 1：在 HTML 元素上添加 `data-annotate` 属性**

```html
<p>
    这是一段文字，其中
    <span data-annotate="underline squiggly red">这里有波浪下划线</span>，
    <span data-annotate="highlight brush green">这里有笔刷高亮</span>，
    <span data-annotate="strike dashed blue">这里有虚线删除线</span>。
</p>
```

**步骤 2：调用 `annotateDocument()` 一次性处理所有标记**

```javascript
var u = new tvs.Annotator();
u.annotateDocument();
```

**属性值格式：** `"操作类型 模板名 颜色"` — 三个值用空格分隔

**错误处理：**
- 参数数量不为 3：在控制台输出 `data-annotate problem with "..." 3 parameters expected`
- 操作类型不是 underline/highlight/strike：输出 `data-annotate problem with "..." unknown operation`

---

## 10. 选区标注（需要 Rangy）

选区标注允许用户在页面上选中文本后，对选中的部分添加标注。

### 前置依赖

```html
<!-- Rangy Core 和 ClassApplier 模块 -->
<script src="rangy-core.js"></script>
<script src="rangy-classapplier.js"></script>
```

### 使用方式

```javascript
var u = new tvs.Annotator();

// 用户选中文本后调用
document.getElementById('btn-underline').addEventListener('click', function() {
    u.underlineSelected('solid', 'red');
});

document.getElementById('btn-highlight').addEventListener('click', function() {
    u.highlightSelected('brush', 'yellow');
});

document.getElementById('btn-strike').addEventListener('click', function() {
    u.strikeSelected('dashed', 'gray');
});
```

### 取消选区标注

对选区标注创建的元素调用 `unannotateElement()` 即可：

```javascript
// 点击标注元素或被标注文本时取消标注
document.body.addEventListener('click', function(e) {
    var el = e.target;
    if (el.classList.contains('tvs-annotated-text') ||
        el.classList.contains('tvs-annotate-element')) {
        u.unannotateElement(el);
    }
});
```

### 内部机制

1. 首次调用时初始化 Rangy 并创建 `ClassApplier`（对 `tvs-annotated-text` class）
2. 将选区中的文本用 `<span class="tvs-annotated-text">` 包裹
3. 遍历选区中所有 Range 的 Nodes，找到带有 `tvs-annotated-text` class 的元素
4. 对找到的所有元素执行标注
5. `unannotateElement()` 会同时撤销 Rangy 的 class 包裹和移除标注 DOM 元素

---

## 11. 定位器系统 — IPositioner

定位器决定了标注覆盖层相对于目标元素的位置。库内置了三种定位器。

### IPositioner 接口

```javascript
/**
 * @param {Object} elementRect  目标元素的矩形区域 {left, top, bottom, width, height}
 * @param {number} annotationHeight  标注的配置高度
 * @return {Object} {left, top, width, height}
 */
getPosition(elementRect, annotationHeight)
```

### 内置定位器对比

| 定位器 | 水平位置 | 垂直位置 | 宽度 | 高度 |
|--------|---------|---------|------|------|
| `underlinePositioner` | 同元素左边缘 | `元素底部 - 元素高度 × 0.1` | 同元素宽度 | 配置的 `height` 值 |
| `highlightPositioner` | 同元素左边缘 | 同元素顶部 | 同元素宽度 | 同元素高度（忽略配置的 height） |
| `strikePositioner` | 同元素左边缘 | `元素顶部 + (元素高度 - 标注高度) / 2`（垂直居中） | 同元素宽度 | 配置的 `height` 值 |

**注意：** `highlightPositioner` 的特殊之处在于它使用元素本身的高度而非配置的 `height` 值，因此 `setHighlightOptions({ height: ... })` 不会影响高亮的覆盖区域高度。

---

## 12. 标注信息对象 — ElementAnnotationInfo

每个被标注的元素都会关联一个 `ElementAnnotationInfo` 对象，存储标注状态信息。

### 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `type` | `string` | 使用的模板名称，如 `'solid'`、`'squiggly'` |
| `color` | `string` | 标注颜色 |
| `annotationElements` | `Array.<Element>` | 标注产生的 DOM 覆盖层元素数组（多行文本会有多个） |
| `annotatedElement` | `Element` | 当前被标注的 DOM 元素 |
| `annotatedElements` | `Array.<Element>` | 同批标注的所有元素（当 `annotate()` 传入数组时） |

### 方法

| 方法 | 说明 |
|------|------|
| `remove()` | 移除所有标注 DOM 元素并清除关联引用 |

### 获取方式

`underline()`、`highlight()`、`strike()` 方法的返回值就是 `ElementAnnotationInfo` 数组：

```javascript
var infos = annotator.underline(element, 'solid', 'red');
console.log(infos[0].type);   // 'solid'
console.log(infos[0].color);  // 'red'

// 手动移除标注
infos[0].remove();
```

### 存储机制

标注信息以自定义属性的形式附加在 DOM 元素上：
- 被标注元素：`element['_underliner_info']`、`element['_highlighter_info']`、`element['_striker_info']`
- 覆盖层元素：`overlayElement['_underliner_for']`（指向被标注的原始元素）

---

## 13. CSS 文件说明

`css/annotator.css` 是库运行必需的样式文件，必须引入。

```css
/* 标注覆盖层容器 */
.tvs-annotate-element {
    transition: width 0.5s ease-in-out;  /* 宽度变化动画 */
    pointer-events: none;                 /* 不拦截鼠标事件 */
    overflow: hidden;                     /* 隐藏溢出内容 */
}

/* 内部表格布局 */
.tvs-annotate-element table {
    width: 100%; height: 100%;
    border-spacing: 0; padding: 0; margin: 0; border: none;
}

/* 表格单元格 */
.tvs-annotate-element table td {
    padding: 0; height: 100%; border: none; position: relative;
}

/* stretch 模式的 img 元素 */
.tvs-annotate-element table td img {
    transform-origin: 0 0;                /* 变换基点在左上角 */
    position: absolute; left: 0; top: 0;
    border: none; margin: 0; padding: 0;
    max-width: initial; max-height: initial;
}
```

**关键设计：**
- `pointer-events: none` 确保标注覆盖层不会阻碍对底层文本的鼠标交互
- `transition: width 0.5s` 提供标注出现时的宽度展开动画效果
- `transform-origin: 0 0` 确保 stretch 模式的缩放从左上角开始

---

## 14. 窗口缩放自适应

库会自动监听 `window.resize` 事件，当窗口尺寸变化时重新计算并刷新所有标注的位置。

**实现细节：**
- 每种标注类型的 `AnnotatorImpl` 实例在构造时注册 resize 监听
- 使用 `goog.Throttle` 节流（50ms 间隔），防止频繁触发导致性能问题
- 每个类型只注册一次监听（通过 `windowResizeHandlers` 字典去重）
- 刷新时遍历页面上所有带对应 CSS class 的元素（`tvs-underliner`、`tvs-highlighter`、`tvs-striker`），重新计算 `getClientRects()` 并调整覆盖层位置

**滚动偏移处理：** 标注位置计算会加上 `window.pageYOffset`（垂直滚动偏移），兼容 IE8（回退到 `document.documentElement.scrollTop` 或 `document.body.scrollTop`）。

---

## 15. 多行文本处理原理

textAnnotator 的一大特点是能够正确处理多行文本。当一个 `<span>` 等行内元素跨越多行时，库会为每一行单独创建标注覆盖层。

**工作流程：**

1. 调用 `element.getClientRects()` 获取元素在每一行的矩形区域（Rect）
2. 对每个 Rect 创建一个独立的标注 `<div>`，绝对定位到对应位置
3. 所有标注 div 都挂载在 `document.body` 上

**刷新逻辑（refreshAnnotation）：**

当窗口缩放导致文本重排时：
1. 重新获取 `getClientRects()`
2. **复用已有的标注元素**：调整位置和尺寸
3. **删除多余的元素**：如果行数减少
4. **创建新元素**：如果行数增加

**动画效果：** 新创建的标注覆盖层初始宽度为 0，通过 `setTimeout(..., 10)` 在下一帧设置为目标宽度，配合 CSS transition 产生展开动画。

---

## 16. 完整示例

### 示例 1：基本用法

```html
<!DOCTYPE html>
<html>
<head>
    <link href="css/annotator.css" rel="stylesheet">
</head>
<body>
    <p>
        <span id="text1">这段文字会有下划线。</span>
        <span id="text2">这段文字会有高亮。</span>
        <span id="text3">这段文字会有删除线。</span>
    </p>

    <script src="build/annotator.min.js"></script>
    <script src="js/AnnotatorExtra.js"></script>
    <script>
        var u = new tvs.Annotator();

        u.underline(document.getElementById('text1'), 'squiggly', 'red');
        u.highlight(document.getElementById('text2'), 'brush', 'yellow');
        u.strike(document.getElementById('text3'), 'dashed', 'gray');
    </script>
</body>
</html>
```

### 示例 2：声明式 + 自定义选项

```html
<p>
    <span data-annotate="underline solid green">绿色实线下划线</span>
    <span data-annotate="highlight solid orange">橙色高亮</span>
</p>

<script>
    var u = new tvs.Annotator();

    // 先设置选项
    u.setUnderlineOptions({ height: 8, opacity: 1.0 });
    u.setHighlightOptions({ opacity: 0.3 });

    // 然后批量标注
    u.annotateDocument();
</script>
```

### 示例 3：选区标注 + 点击取消

```html
<p id="content" style="display: inline">
    选中这段文字的一部分，然后点击按钮添加标注。点击已标注的文字可以取消标注。
</p>

<button id="btn-ul">下划线</button>
<button id="btn-hl">高亮</button>

<!-- Rangy 依赖 -->
<script src="rangy-core.js"></script>
<script src="rangy-classapplier.js"></script>
<script src="build/annotator.min.js"></script>
<script>
    var u = new tvs.Annotator();

    document.getElementById('btn-ul').addEventListener('click', function() {
        u.underlineSelected('solid', 'red');
    });

    document.getElementById('btn-hl').addEventListener('click', function() {
        u.highlightSelected('brush', 'yellow');
    });

    // 点击标注元素取消标注
    document.body.addEventListener('click', function(e) {
        var el = e.target;
        if (el.classList.contains('tvs-annotated-text') ||
            el.classList.contains('tvs-annotate-element')) {
            u.unannotateElement(el);
        }
    });
</script>
```

### 示例 4：自定义模板

```javascript
// 添加一个三角波浪模板
tvs.AnnotatorDictionary.svgTemplates['triangle-wave'] = new tvs.Template(
    new tvs.SvgTemplatePart(
        '<polyline points="0,10 5,0 10,10" ' +
            'stroke="{0}" stroke-width="2" fill="none"/>',
        10,       // 画布宽度 10px
        10,       // 画布高度 10px
        '*',      // 自适应宽度
        'repeat'  // 重复平铺
    )
);

// 添加一个两端带箭头的复合模板
tvs.AnnotatorDictionary.svgTemplates['arrow-line'] = new tvs.Template([
    new tvs.SvgTemplatePart(
        '<polygon points="0,5 10,0 10,10" fill="{0}"/>',
        10, 10, 'height', 'repeat'
    ),
    new tvs.SvgTemplatePart(
        '<line y2="5" x2="10" y1="5" x1="0" stroke-width="2" stroke="{0}"/>',
        10, 10, '*', 'repeat'
    ),
    new tvs.SvgTemplatePart(
        '<polygon points="10,5 0,0 0,10" fill="{0}"/>',
        10, 10, 'height', 'repeat'
    )
]);

// 使用
var u = new tvs.Annotator();
u.underline(myElement, 'triangle-wave', 'blue');
u.strike(myElement, 'arrow-line', 'red');
```

### 示例 5：批量标注多个元素

```javascript
var u = new tvs.Annotator();
var elements = document.querySelectorAll('.important-text');

// 传入数组批量标注
u.underline(Array.prototype.slice.call(elements), 'solid', 'red');
```

---

## 17. 构建与编译

项目使用 Google Closure Compiler (通过 plovr) 进行编译。

**编译配置（plovr-config.js）：**
- 编译模式：`ADVANCED`（高级优化，包括代码压缩、变量重命名、死代码移除）
- 检查级别：`VERBOSE`（所有警告视为错误）
- 输出包裹：`(function(){%output%})();`（IIFE 防止全局污染）
- 全局作用域名：`tvsc`
- 已开启 `generateExports`（导出标记了 `@export` 的方法）

**源码依赖关系：**

```
annotator.js (入口)
  ├── tvs.AnnotatorCore (工具函数、定位器)
  ├── tvs.Annotator (公共 API)
  │     ├── tvs.AnnotatorImpl (内部实现)
  │     │     ├── tvs.ElementAnnotationInfo (标注信息)
  │     │     └── tvs.IPositioner (定位器接口)
  │     └── tvs.AnnotatorDictionary (内置模板)
  │           ├── tvs.Template (模板容器)
  │           ├── tvs.SvgTemplatePart (SVG 部件)
  │           └── tvs.ImageTemplatePart (图片部件)
  └── tvs.AnnotatorDictionary
```

---

## 18. 常见问题

### Q: 标注覆盖层会遮挡文字的点击事件吗？

不会。CSS 中设置了 `pointer-events: none`，标注覆盖层不会拦截鼠标事件。

### Q: 标注在窗口缩放后位置不对怎么办？

库已内置 resize 监听和自动刷新机制，正常情况下会自动调整。如果出现问题，检查目标元素是否还在 DOM 中。

### Q: 可以对同一个元素同时加下划线和高亮吗？

可以。三种标注类型由独立的 `AnnotatorImpl` 实例管理，互不干扰。

```javascript
u.underline(element, 'solid', 'red');
u.highlight(element, 'brush', 'yellow');
```

### Q: 重复对同一个元素调用 underline 会怎样？

新的标注会替换旧的。`annotate()` 内部会先调用 `unannotate()` 移除已有标注，再创建新的。

### Q: `data-annotate` 中颜色可以用什么格式？

任意 SVG 支持的颜色格式：颜色名称（`red`、`blue`）、十六进制（`#ff0000`）、RGB（`rgb(255,0,0)`）、RGBA 等。

### Q: 如何列出所有可用的模板名？

```javascript
var u = new tvs.Annotator();
var templates = u.getTemplates();
for (var name in templates) {
    console.log(name);
}
// 输出: squiggly, solid, dotted, dashed, double, combined, brush, demo1
```

### Q: highlight 的 height 选项为什么不生效？

高亮定位器 (`highlightPositioner`) 使用元素本身的高度而非配置的 height 值，这是设计行为——高亮需要覆盖整个文本区域。`height` 选项仅对下划线和删除线有效。

### Q: 标注的 DOM 元素挂载在哪里？

所有标注覆盖层 `<div>` 都被 `appendChild` 到 `document.body` 上，使用 `position: absolute` 绝对定位。
