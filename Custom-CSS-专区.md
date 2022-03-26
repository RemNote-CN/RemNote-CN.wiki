-   [关于本文档](#关于本文档)
    -   [协作方式](#协作方式)
-   [关于 Custom CSS](#关于-custom-css)
    -   [Custom CSS 是什么](#custom-css-是什么)
    -   [Custom CSS 的入口](#custom-css-的入口)
    -   [Custom CSS 的使用](#custom-css-的使用)
    -   [Custom CSS 代码生效逻辑](#custom-css-代码生效逻辑)
    -   [❗关于 1.4 版本后的 CSS](#关于-14-版本后的-css)
-   [CSS 片段](#css-片段)
    -   [1.4 版本依然好用的一些 CSS](#14-版本依然好用的一些-css)
    -   [隐藏默认的卡片箭头](#隐藏默认的卡片箭头)
    -   [修改默认箭头的颜色](#修改默认箭头的颜色)
    -   [隐藏部分悬浮元素和空 Rem 占位符](#隐藏部分悬浮元素和空-Rem-占位符)
    -   [修改悬浮元素灰色图案的颜色](#修改悬浮元素灰色图案的颜色)
    -   [修改 Tag 样式（收缩到一个点）](#修改-Tag-样式收缩到一个点)
    -   [关于 ">>" 和 "← →" 挤在一起的解决方案](#关于--和---挤在一起的解决方案)
    -   [修改窗口过小时展开 SiderBar 的 ">>" 所在位置](#修改窗口过小时展开-siderbar-的--所在位置)
    -   [悬浮 pdf 顶栏（精简按钮节约空间)](#悬浮-pdf-顶栏精简按钮节约空间)
    -   [悬浮 pdf 顶栏（背景透明)](#悬浮-pdf-顶栏背景透明)
    -   [移除 PDF 间的间隙](#移除-PDF-间的间隙)
    -   [顶部显示完整 Rem 路径层级](#顶部显示完整-rem-路径层级)
    -   [h123改变小圆点颜色和大小](#h123改变小圆点颜色和大小)
    -   [css标签 —— 带图标引用](#css标签-带图标引用)
    -   [修改图片放大时的背景色](#修改图片放大时的背景色)
    -   [Reference 弹出窗口改造](#Reference-弹出窗口改造)
    -   [避免图片比例改变](#避免图片比例改变)
    -   [对于一些效果类标签的处理方式](#对于一些效果类标签的处理方式)
    -   [别名显示样式修改](#别名显示样式修改)
-   [CSS 片段（Version 1.4 前）](#css-片段version-14-前)
    -   [通过 CSS Tag 修改单个 Rem
        的文本样式](#通过-css-tag-修改单个-rem-的文本样式)
    -   [通过 CSS Tag 为当前 Rem
        添加删除线](#通过-css-tag-为当前-rem-添加删除线)
    -   [修改公式输入窗口大小](#修改公式输入窗口大小)
    -   [修改复习窗口大小](#修改复习窗口大小)
    -   [修改复习窗口文本样式](#修改复习窗口文本样式)
    -   [修改预览窗口的文本样式](#修改预览窗口的文本样式)
    -   [修改预览窗口中回答的文本样式](#修改预览窗口中回答的文本样式)
    -   [修改标签底色](#修改标签底色)
    -   [隐藏标签的"X"](#隐藏标签的x)
    -   [修改 Rem 文本样式](#修改-Rem-文本样式)
    -   [修改闪卡（Cards）问题和回答的文本样式](#修改闪卡Cards问题和回答的文本样式)
    -   [修改高亮颜色](#修改高亮颜色)
        -   [更浅的高亮颜色（加圆角）](#更浅的高亮颜色加圆角)
        -   [更深的高亮颜色（加圆角）](#更深的高亮颜色加圆角)
        -   [修改高亮样式效果为彩色下划线](#修改高亮样式效果为彩色下划线)
        -   [修改高亮颜色为渐变色](#修改高亮颜色为渐变色)
    -   [修改高亮样式效果为改变文本颜色
        v1](#修改高亮样式效果为改变文本颜色-v1)
    -   [修改高亮样式效果为改变文本颜色
        v2](#修改高亮样式效果为改变文本颜色-v2)
    -   [修改高亮样式效果为改变文本颜色
        v3](#修改高亮样式效果为改变文本颜色-v3)
    -   [修改标题（H1 H2 H3）为居中](#修改标题h1-h2-h3为居中)
    -   [修改 Search Portal
        的背景为浅浅灰色](#修改-search-portal-的背景为浅浅灰色)
    -   [缩小 breadcrumbs 触发高度](#缩小-breadcrumbs-触发高度)
    -   [修改引用 Quote 的文本样式](#修改引用-Quote-的文本样式)
    -   [修改滚动条样式（缩小宽度）](#修改滚动条样式缩小宽度)
    -   [RemNote Library 插件](#remnote-library-插件)
    -   [表格样式（Column Table）](#表格样式column-table)
    -   [Column-Table
        修改版，支持标签定义宽距](#column-table-修改版支持标签定义宽距)
    -   [Codeblock Line Numbers 修改版](#Codeblock-Line-Numbers-修改版)
    -   [引用块（Blockquote）修改版](#引用块blockquote修改版)
    -   [抬高 References 的位置](#抬高-references-的位置)
    -   [动态彩虹字](#动态彩虹字)
    -   [牺牲一种高亮颜色，获得一个删除线样式](#牺牲一种高亮颜色获得一个删除线样式)
    -   [下划线重定义（加大下划线和文字间的距离）](#下划线重定义加大下划线和文字间的距离)
    -   [修正 LaTeX 公式中的下划线](#修正-LaTeX-公式中的下划线)
    -   [加大链接的下划线和文字间的距离](#加大链接的下划线和文字间的距离)
    -   [在预览和引用 portal 中隐藏别名
        alias](#在预览和引用-portal-中隐藏别名-alias)
    -   [侧边批注（通过打 Tag 实现）](#侧边批注通过打-tag-实现)
    -   [Pop 批注（通过打 Tag 实现）](#Pop-批注通过打-tag-实现)
    -   [Pop 批注 V2](#Pop-批注-V2)
    -   [修改引用 Rem Reference 样式（竖线及文本）](#修改引用-Rem-Reference-样式竖线及文本)
    -   [在引用 Rem Reference 前后添加方括号](#在引用-Rem-Reference-前后添加方括号)
    -   [隐藏引用 Rem Reference 的父级 Rem 名](#隐藏引用-Rem-Reference-的父级-Rem-名)
    -   [修改多窗口模式的窗口样式（节约窗口空间）](#修改多窗口模式的窗口样式节约窗口空间)
    -   [应对多窗口和小窗口下 Rem 前的 ··· 无法完整显示的问题](#应对多窗口和小窗口下-Rem-前的-···-无法完整显示的问题)
    -   [修改当前聚焦的 Rem 的显示样式（添加醒目边框）](#修改当前聚焦的-Rem-的显示样式添加醒目边框)
    -   [修改当前聚焦的 Rem 的显示样式（高亮前面的线）](#修改当前聚焦的-Rem-的显示样式高亮前面的线)
    -   [修改复选框（checkbox）为圆形](#修改复选框checkbox为圆形)
-   [CSS 主题](#css-主题)
    -   [Light Blue Theme（示例）](#light-blue-theme示例)
    -   [RemNote Light Theme](#RemNote-Light-Theme)
    -   [RemNote Dark Theme](#RemNote-Dark-Theme)
    -   

# 关于本文档

本文档提供的 CSS
代码片段，**互相之间可能存在冲突**，请按需使用并自行判断是否冲突。CSS
代码来源为 [Remnote论坛](https://forum.remnote.io/)、[RemNote
Library](https://hannesfrank.github.io/remnote-library/#/library)、群内分享和自行编写。建议使用者对
CSS 有一些基本的了解。

## 协作方式

本文档都是 CSS
代码片段，直接在文档内添加内容即可，文档内容以**二级标题**为基准，有需要可以再细分到三级标题。

本文档使用 `pandoc`
进行**格式化**和**目录生成**，命令：`pandoc -s --toc Target.md -o Target.md`

> 由于 pandoc 目前似乎存在一些bug，所以更建议手动添加或不添加目录。
>
> 已知问题如下：
>
> 1. 一些英文后接空格的情况下，会产生**软换行**
>
> 2. 生成的目录在 Typora 中无法正常跳转（GitHub 及VS Code 中正常）
>
> 3. ```code
>    ``` css 会被转化为 ```{.css}
>    ```

也可以自行在目录**手动添加目录项**，只要显示效果正常即可，懒得添加目录的，也可以等待他人重新生成目录。

# 关于 Custom CSS

## Custom CSS 是什么

Custom CSS 是 RemNote 向客户提供的功能，通过自定义 CSS 能够改变 RemNote
的界面样式并实现一些 RemNote 未提供的功能

![Custom CSS](img/Custom_CSS.png)

## Custom CSS 的入口

这里提供两种方法进入 Custom CSS

1.  `Settings` → `Interface` → `Add Custom CSS`

    ![Settings → Interface → Add Custom
    CSS](img/image-20210414230932579.png)

2.  快捷键 `Ctrl` + `P` 打开搜索框 → 输入`Custom CSS` 搜索，进入 Custom
    CSS 文档页面

![image-20210414231316799](img/image-20210414231316799.png)

## Custom CSS 的使用

最简单的步骤：

1. 进入 `Custom CSS`
2. 点击文档上方的 `Add Blank CSS Block` 添加一段空白的 CSS 代码块
3. 把你需要使用的 CSS 代码段 粘贴进去

🎉 这样你的 CSS 就生效了



**💡注意事项**：

1. 代码块类型需为 `CSS`
2. 需要应用生效的代码块，其所有父级 Rem 不能处于被勾选（finished）的状态

## Custom CSS 代码生效逻辑

一些朋友刚开始使用 **Custom CSS**
代码的时候可能会因为界面是英文的而没有注意到一些使用提示👇

![Custom CSS](img/Custom_CSS.png)

虽然有些没必要，但是还是决定将这段话翻译一下：

> 这个 Power-up Rem 用于将**自定义CSS**添加到您的知识库中。**任何下级
> CSS
> 代码块中的样式**都将被全局应用。可以通过在代码块的任何**上级Rem上标记
> "finished" todo 框**来禁用代码块。
>
> 警告！仅从您信任的来源添加CSS。

**💡举个例子**：

这是一段示例
CSS，作用为**将所有文本的颜色都改为红色**（请避免使用这种糟糕的代码）。目前这段代码的**上级Rem**（即"Red
Text"）是被勾选的（即 TODO
状态为"finished"）可以看到，目前这段代码未生效。👇

![CSS 未生效](img/UaUEZaESMeYYoGbpNt5zaA)

当我们取消勾选时，这段 CSS 代码开始全局生效，所有文字变为红色。👇

![CSS 已生效](img/iyDwMNR_g0eGIy6-UP9lXg)

## ❗关于 1.4 版本后的 CSS

⚠ **1.5 版本补充：**目前 RemNote 已经更新到 1.5 版本，`data-rem-container-tags` 已恢复，相关 CSS 试了一下，表格和看板都已经修复，以下内容暂且保留

---

由于 1.4 版本更新后，RemNote 的 CSS 产生了许多变化，有必要在此做出一些说明。



> 这是 frank 对 CSS 的说明：[链接](https://forum.remnote.io/t/css-all-breaks-down-and-can-t-be-customized/6557/6)
>
> ![image-20210920191643484](img/image-20210920191643484.png)
>
> 因为后面的机翻云里雾里的，就不全部展示了



**🌈CSS 生效问题**

1. 对于不是通过打标签生效的 CSS，如果没有发生布局样式的改变，依然能够生效（如字体、字号）

2. 对于通过打标签生效的 CSS，似乎是由于 Rem 的选择方式（tree-node-container）发生了变化（咱也不懂），导致<u>对多个Rem（Rem 及其子 Rem） 起作用的 CSS 失效</u>（如各种表格样式、看板、block-quote-tree）

   对于<u>只对单个 Rem 生效的 CSS，应该是可以正常生效的</u>（如 divider、block-quote），把 CSS 里的 `data-rem-container-tags~=` 改成 `data-rem-tags~=` 即可

   

**💡一些注意点**

1. 由于目前 Custom CSS 的优先级存在一定的混乱，导致自定义的 Custom CSS 优先级低于 RemNote 预设的 CSS，许多的 CSS 需要加上 `!important` 才能生效。

   优先级混乱可能会导致 CSS 相互影响，所以如果不确定，建议不要随意改动，等待后续修复。

2. 原本许多 CSS 本身只是因为 RemNote 存在的一些缺陷或者不方便的地方而做出的无奈之举，所以失效也没什么可惜的。至于确实有实际用处的 CSS，后续也会慢慢修复，这也需要时间。

3. 1.4 版本更新确实使 RemNote 的整体使用体验得到了大幅改善，许多问题也得以解决（如深受困扰的公式、图片抖动问题），强烈建议更新。但是如果对表格、看板之类的 CSS 存在刚需，且对于更新后的改进点还能忍耐的用户，建议再等等。



**💬关于 CSS 片段**

1. 为了避免混乱，原 CSS 片段原则上不再更新
2. 新开 1.4 版本后的 CSS 片段进行记录



# CSS 片段

## 1.4 版本依然好用的一些 CSS

> 不是全部，只是稍微捞了几个

1. [隐藏标签的"X"](#隐藏标签的x)
2. [修改当前聚焦的 Rem 的显示样式（添加醒目边框）](#修改当前聚焦的-Rem-的显示样式添加醒目边框)
3. [修改当前聚焦的 Rem 的显示样式（高亮前面的线）](#修改当前聚焦的-Rem-的显示样式高亮前面的线)
4. [修改多窗口模式的窗口样式（节约窗口空间）](#修改多窗口模式的窗口样式节约窗口空间)
5. [隐藏引用 Rem Reference 的父级 Rem 名](#隐藏引用-Rem-Reference-的父级-Rem-名)
6. [修改引用 Rem Reference 样式（竖线及文本）](#修改引用-Rem-Reference-样式竖线及文本)
7. [加大链接的下划线和文字间的距离](#加大链接的下划线和文字间的距离)
8. [下划线重定义（加大下划线和文字间的距离）](#下划线重定义加大下划线和文字间的距离)
9. [抬高 References 的位置](#抬高-references-的位置)
10. [修改滚动条样式（缩小宽度）](#修改滚动条样式缩小宽度)
11. [修改引用 Quote 的文本样式](#修改引用-Quote-的文本样式)
12. [修改预览窗口中回答的文本样式](#修改预览窗口中回答的文本样式)



## 隐藏默认的卡片箭头

使用了 Rem Type and Practice Direction 的 CSS，新版本的箭头和原来的箭号会共存

![image-20210918004415057](img/image-20210918004415057.png)

使用以下代码段可隐藏默认的黑色箭头

```css
.separator-symbol{
	font-size:0px;
}
```

> ❗这个还是有点问题，因为加箭头的方式是跟着symbol走的，更新后的 CSS 有的地方会出现不只一个symbol，连带着导致 Rem Type and Practice Direction 的箭头也变成两个了
>
> 所以我目前使用的是[修改默认箭头的颜色](#修改默认箭头的颜色)，目前使用感觉还行



## 修改默认箭头的颜色

![image-20210927025549703](img/image-20210927025549703.png)

CSS:

 ```css
 .rem-container--forwards-practice-enabled .separator-symbol{color:green;}
 .rem-container--backwards-practice-enabled .separator-symbol{color:blue;}
 .rem-container--forwards-practice-enabled.rem-container--backwards-practice-enabled
  .separator-symbol{color:goldenrod;}
 .rem-container.rem-container--forwards-practice-disabled.rem-container--backwards-practice-disabled
   .separator-symbol{color:red;}
 ```

>  看颜色也知道对应的是是啥，不解释了



## 隐藏部分悬浮元素和空 Rem 占位符

隐藏六个点、展开伸缩三角形、空 Rem 前的加号、空 Rem 占位符

![image-20210918005052152](img/image-20210918005052152.png)

> 不用担心隐藏了六个点怎么移动 Rem，拖动 Rem 前的圆点即可（portal 的六个点不会被隐藏，另外，<u>拖动 portal 的边框也可以移动 portal</u>）

💡 前三个无所谓，可以考虑**隐藏占位符**，在对空 Rem 进行中文输入的时候会重叠👇

![image-20210918005329533](img/image-20210918005329533.png)

```css
/* 隐藏六个点 */
div.six-dot{
	display:none;
}

/* 隐藏展开收缩三角形 */
span.toggle-collapse-button{
	display:none;
}

/* 隐藏加号 */
span.plus-button{
	display:none;
}

/* 隐藏空 Rem 提示文本*/
div.rich-text-editor-placeholder{
	display:none;
}
```



> 💡有人觉得把加号隐藏之后一片空白不容易辨认，所以有了以下这段 CSS，作用是把加号隐藏，然后补上一个和 bullet 差不多的点点 `\00A0` 是一个空格，`●` 就是点点，具体点点要多大可能需要根据实际情况调整
>
> 点击 `●`，和原本的加号功能一样，只是换了个图案，就不上图了
>
> ❗啊，记得要把隐藏加号的 CSS 去掉哦
>
> ```css
> /* 加号替换为 bullet(伪) */
> span.plus-button .text-gray-15{
> 	display:none!important;
> }
> span.plus-button:before{
> 	content:'\00A0\00A0\00A0●';
>    	font-size:8px;
> }
>    ```



## 修改悬浮元素灰色图案的颜色

![image-20210927030252068](img/image-20210927030252068.png)

就是六个点、展开折叠三角形、加号 这三个图案的颜色

```css
/* 按钮背景色 */
.six-dot, .toggle-collapse-button, .plus-button{
	/* background:red; */
}
/* 灰色图案颜色 */
.text-gray-15{
	color:#506CF7;
	opacity:0.8; /* 有试过同一种颜色，靠透明度在 区分是否 hover，但是感觉效果不太理想，所以还是用了两种颜色 */
}

/* 当鼠标放到图案上时，颜色变化 */
.six-dot:hover .text-gray-15{
	color:#0231BF;
}
.toggle-collapse-button:hover .text-gray-15{
	color:#0231BF;
}
.plus-button:hover .text-gray-15{
	color:#0231BF;
}

/* 六个点左边加个棍儿 不想要就删掉 */
.six-dot{
	border-left:2px solid #7389F9;
	border-radius:0px;
	padding-left:5px;
}
```





## 修改 Tag 样式（收缩到一个点）

> 突然发现之前一直没有记录这段，现在补上



![image-20210919202110000](img/image-20210919202110000.png)



CSS：

```css
/* 隐藏标签的X */
.hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete {display: none;}

/* 标签默认收缩至一个圆点 */
.hierarchy-editor__tag-bar__tag {
	font-size:0px!important;/* 默认 12*/
	padding: 6px 6px!important;/* 这个数值可能需要根据具体情况微调 */
}

/* 鼠标放上去时恢复 */

.hierarchy-editor__tag-bar__tag:hover { 
	font-size:12px!important;    
} 
.hierarchy-editor__tag-bar__tag:hover .hierarchy-editor__tag-bar__tag__delete {display: inline;}
```

> 💡这里提供的代码是**对所有标签生效**的，<u>实际上我并不建议这么做</u>。我认为标签本身是能够承载信息的，每次都要移动到标签上才能看到标签名可能存在效率的损失。（当然这可能是因为我很少使用标签所产生的主观臆断，毕竟每个人的用法也是不同的）
>
> 同时，在存在多个标签时，展开这些标签也显得困难（移开就会收缩），可能存在一些不便（这个是客观存在的）。
>
> 
>
> 所以我更建议对自己确实需要隐藏的标签应用这些 CSS，以 Rem 名 `Tag` 为例：
>
> ```css
> [data-rem-tags~="tag"] .hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete {display: none;}
> ```
>
> 在前面添加 `[data-rem-tags~="Tag"]` 即可隐藏标签名为 `Tag` 的标签的 `X`
>
> 
>
> > ❗注意，以标签 `Tag` 为例，当目标 Rem 打上 `Tag` 标签后，目标 Rem 如果存在多个标签，那这几个标签都会被应用该效果（它的生效范围是被打上 tag 的那个 Rem 的 `tag-bar` 里的内容，而不是某个具体的 tag 标签）



## 关于 ">>" 和 "← →" 挤在一起的解决方案

> 本来被隐藏的前进后退不知道什么时候又被加回来了，结果和 sidebar 的展开按钮重叠了😓

![image-20210921061654266](img/image-20210921061654266.png)

把按钮往右推一点就行了

![image-20210921061815405](img/image-20210921061815405.png)

CSS：

```css
.navigation-bar{
	padding-left:50px;
}
```



## 修改窗口过小时展开 SiderBar 的 ">>" 所在位置

目前窗口太小的时候会变成这样👇（它居然另起一行……）

![image-20210921060010069](img/image-20210921060010069.png)

> 令本就逼仄的空间更加雪上加霜❄❄

frank 给了个解决方案：[CSS for help. Put the top bar on the left corner](https://forum.remnote.io/t/css-for-help-put-the-top-bar-on-the-left-corner/6567)

我在这段神奇代码之上改了两版

> 看 frank 的说法，这个按钮具体放在哪里好像他们还没想明白，后续可能还会变动



**1. 保持原位**

![image-20210921061044370](img/image-20210921061044370.png)

```css
.document-sidebar--collapsed--horizontal {
  width: 30px !important;
  height: 30px !important;
  position: absolute;
  z-index: 10;
  border:  white;
  }
```



**2. 下移**

![image-20210921061143205](img/image-20210921061143205.png)

```css
.document-sidebar--collapsed--horizontal {
  width: 30px !important;
  height: 30px !important;
  position: absolute;
  bottom: 16px;
  left: 16px;
  z-index: 10;
  border: 1px solid #c8c8c8;
  border-radius: 4px;
  background: white;
}
.document-sidebar--collapsed--horizontal > div > div {
  left: 0 !important;
  height: 22px !important;
  width: 22px !important;
}
```

> 其实下移就是改了个按钮的大小，感觉原来的太大了😓



## 悬浮 pdf 顶栏（精简按钮节约空间）

> 💡默认隐藏了关闭按钮`X`，建议配合[修改多窗口模式的窗口样式（节约窗口空间）](#修改多窗口模式的窗口样式节约窗口空间)使用
>
> ❗目前（Version 1.7.6）CSS 发生了一些变化，但是我懒得改，有需要可以看下一个的**背景透明**的 CSS 照着改，主要是元素的名字发生了变化

![image-20210926181355770](img/image-20210926181355770.png)

CSS:

```css
/* 按钮颜色 */
.pdf-viewer__header .pdf-viewer__button{color:black!important;}

/* 大纲按钮颜色 */
.pdf-viewer__button.pdf-viewer__button__add-outline.css-gBppKj{
	stroke: black;
}

/* 回收纵向空间(弃用）
.PdfHighlighter {
    height: calc(100% + 10px);
}*/

/* PDF 切换和大纲按钮 */
.pdf-viewer__header{
  	position: fixed;
  	left:30px;
  	top:0px;
  	height:30px;
  	z-index: 999;
  	border:  white;
  	border-radius:5px;
  	background:white;
}

/* 页码 */
.pdf-viewer__header__page-number{
	position: fixed;
  	left:45%;
  	top:0px;
  	color:black!important;
  	background:white;
  	border-radius:5px;
}
/* 页码左侧 */
.pdf-viewer__header__page-number__input {
	color:black!important;
}
.pdf-viewer__header .pdf-viewer__header__page-number .pdf-viewer__header__page-number__input:focus {
    background-color: #fff!important;
    border-radius:5px;
}

/* header 右侧 */
.pdf-viewer__header__right{display:none!important;}

/* 问号 */
svg.pdf-viewer__button.css-drbSAB{
	display:none!important;
}
```

## 悬浮 pdf 顶栏（背景透明）

> 按钮默认 50% 透明度，鼠标放上去恢复 100%
>
> 💡默认隐藏了关闭按钮`X`，建议配合[修改多窗口模式的窗口样式（节约窗口空间）](#修改多窗口模式的窗口样式节约窗口空间)使用

![image-20220326122454110](img/image-20220326122454110.png)

CSS:

```css
/* 顶栏默认 50% 透明度*/
.pdf-viewer__header{
	opacity:0.5;
}
/* 鼠标放上去恢复 100% 透明度 */
.pdf-viewer__header:hover{
	opacity:1;
}


/* 按钮颜色 */
.pdf-viewer__header .pdf-viewer__button{
	color:black!important;
}


/* 大纲按钮颜色 */
.pdf-viewer__button.pdf-viewer__button__add-outline{
	stroke: black;
	fill:black!important;
}

/* 回收纵向空间(弃用）
.PdfHighlighter {
    height: calc(100% + 10px);
}*/

/* PDF 切换和大纲按钮 */
.pdf-viewer__header{
  	position: fixed;
  	left:30px;
  	top:0px;
  	height:30px;
  	z-index: 999;
  	border:  white;
  	border-radius:5px;
  	background:transparent;
}

/* 页码悬浮 */
.pdf-viewer__header__page-number{
	position: fixed;
  	left:45%;
  	top:0px;
  	color:black!important;
  	background:transparent;
  	border-radius:5px;
}

/* 当前页码颜色修改 白→黑 */
.pdf-viewer__header__page-number__input {
	color:black!important;
}

/* 当前页码背景色修改 黑→透明 */
.pdf-viewer__header .pdf-viewer__header__page-number .pdf-viewer__header__page-number__input:focus {
    background-color: transparent!important;
}

/* header 右侧悬浮 */
.pdf-viewer__header__right{
	position: fixed;
  	right:50px;
  	top:0px;
  	color:black!important;
  	background:white;
  	border-radius:5px;
  	background:transparent;
}

.pdf-viewer__button__search.cursor-pointer > svg{
	stroke: black;
	stroke-width:2;
}

/* 搜索按钮后面的所有兄弟元素（放大、缩小按钮）
   缩放按钮颜色修改，大小微调 */
.pdf-viewer__button__search.cursor-pointer ~ svg{
	stroke: white;	
	stroke-width:0.5;
	fill:black!important;
	height:22px!important;
}

/* 隐藏关闭按钮 X */
.pdf-viewer__button.mt-\[3px\]{
	display:none!important;
} 
```



## 移除 PDF 间的间隙

> 这就不上图了，啥意思都明白，就是上下两张 pdf 之间的空间嘛
>
> 
>
> 💡我试了一下，删除了之后感觉不是很有辨识度（当然这和 pdf 本身的内容有关）
>
> 所以可以稍微留一点，本来是 `margin: 0 auto 10px;` 改成 `margin: 0 auto 2px;` 的样子

CSS：

```css
.pdfViewer.removePageBorders .page {
	margin: 0 auto 0; /* 第二个 0 设成 2px 左右可能更好一点 */
}
```



## 顶部显示完整 Rem 路径层级

目前顶部的路径是**只能显示一行**的，一旦过长就看不见了，在需要明确往上回溯在具体层级的时候会遇到困难（找不到当前 rem 的父 rem）

![image-20210929212742275](img/image-20210929212742275.png)

用了 CSS 以后可以显示（相对）完整的路径

![image-20210929213255831](img/image-20210929213255831.png)

~~当然你也看到了，实际上也显示不完整的，大概极限是在三行的样子。大部分情况下已经够用了，所以暂时懒得折腾了😂~~问题解决，往下看

CSS:

```CSS
.document-header-top-bar .flex {display:inline;}
```

💡在论坛（[how-to-show-full-breadcrumbs-on-document-view](https://forum.remnote.io/t/how-to-show-full-breadcrumbs-on-document-view/8084)）发现了一段，和上面这个配合起来刚好可以用

```css
.document-header-top-bar {
	height: fit-content;
}
.document-header-top-bar > div > div {
	flex-wrap: wrap;
}
```

👆只用这个会把中间的路径省略掉，但是**父 Rem 是保留的**，一般情况下已经够了👇

![image-20211108065847351](img/image-20211108065847351.png)



如果配合前面的那段，就可以完整显示全部的路径👇可以看到，不会挤在一起了

![image-20211108065943453](img/image-20211108065943453.png)

## h123改变小圆点颜色和大小

![image-20211018134221529](img/image-20211018134221529.png)

```CSS
.rem-container--header-1 .rem-bullet,
.rem-container--header-1 .rem-bullet--in-list {
  border-color: #fff;
  height: 12px;
  width: 12px;
}
.rem-container--header-1 .rem-bullet__number {
  color: #e92525;
}
.rem-container--header-1 .rem-bullet__container .rem-bullet,
.rem-container--header-1 .rem-bullet__container .rem-bullet--in-list {
  background-color: #e92525;
}
.rem-container--header-1 .rem-bullet__container .rem-bullet__icon > path {
  fill: #e92525;
}
.rem-container--header-1 .rem-text.rem-header--1 {
  font-size: 1rem;
}
.rem-container--header-2 .rem-bullet,
.rem-container--header-2 .rem-bullet--in-list {
  border-color: #fff;
  height: 10px;
  width: 10px;
}
.rem-container--header-2 .rem-bullet__number {
  color: #2f00ff;
}
.rem-container--header-2 .rem-bullet__container .rem-bullet,
.rem-container--header-2 .rem-bullet__container .rem-bullet--in-list {
  background-color: #2f00ff;
}
.rem-container--header-2 .rem-bullet__container .rem-bullet__icon > path {
  fill: #2f00ff;
}
.rem-container--header-2 .rem-text.rem-header--2 {
  font-size: 1rem;
}
.rem-container--header-3 .rem-bullet,
.rem-container--header-3 .rem-bullet--in-list {
  border-color: #fff;
  height: 8px;
  width: 8px;
}
.rem-container--header-3 .rem-bullet__number {
  color: #f751f7;
}
.rem-container--header-3 .rem-bullet__container .rem-bullet,
.rem-container--header-3 .rem-bullet__container .rem-bullet--in-list {
  background-color: #f751f7;
}
.rem-container--header-3 .rem-bullet__container .rem-bullet__icon > path {
  fill: #f751f7;
}
.rem-container--header-3 .rem-text.rem-header--3 {
  font-size: 1rem;
}
```
> color和fill的都是颜色，border-color是收缩时的阴影色

## css标签-带图标引用

![image-20211018134246757](img/image-20211018134246757.png)

```CSS
.rem[data-rem-tags~="warn"] > div:first-child .rem-text > div {
  background-color: #fff8e8;
  border-left: 5px solid #f1b13a;
  padding: 6px 11px !important;
}
.rem[data-rem-tags~="warn"]
  > div:first-child
  .rem-container--compact
  .rem-text
  > div {
  margin: -2.5px 0;
}
.rem[data-rem-tags~="warn"]
  > div:first-child
  .rem-container
  .rem-text
  > div:before {
  background: #f1b13a;
  content: "";
  float: left;
  height: 16px;
  left: -1px;
  -webkit-mask-image: url(https://hannesfrank.github.io/remnote-css-rem-types/assets/concept.svg);
  mask-image: url(https://hannesfrank.github.io/remnote-css-rem-types/assets/concept.svg);
  -webkit-mask-repeat: no-repeat;
  mask-repeat: no-repeat;
  -webkit-mask-size: contain;
  mask-size: contain;
  position: relative;
  top: 3px;
  width: 20px;
}
```
> 可以根据需要做加几个颜色和图标不同的标签



## 修改图片放大时的背景色

> 怎么说呢，不知道是不是和换了个更大的显示器有关，感觉把图片放大的时候，纯黑的背景色随着图片放大的动画向我袭来时莫名给我很强的压迫感（特别是 RemNote 全屏的时候）（让我想起了那张平视角度的海水潮来潮去的动图，大概和那种感觉有些类似？）

效果就是半透明背景色，没啥好上图的，CSS 如下：

```css
/* 图片放大的背景色黑色改半透明 */
body > div{
	background-color: rgba(0,0,0,0.5)!important;
}
/* 修正弹出菜单的背景色 */
.popup-menu{
	background-color:white!important;
}
```



## Reference 弹出窗口改造

> 目的：使单击/右键 reference 显示的弹出菜单展示更多信息（因为这个可以滚动，比 preview 强点），精简菜单项
>
> 已知副作用：**所有**点击弹出的窗口（如点击 rem 前的 6 个点弹出的窗口、点击闪卡箭头弹出的窗口等）会变得更宽。（元素是按层级关系硬推的，这些窗口都没名字啊😭）**半屏使用影响不大，全屏使用较为影响**

![image-20211017221748505](img/image-20211017221748505.png)

> 💡注意几点：
>
> 1. 这个窗口看不到这个 Rem 卡片的反面
> 2. 如果没有子 Rem，无法显示反向链接（reference），只有一个孤零零的标题。（至少要有一个空白的子 Rem，它才能显示 reference）
> 2. ~~窗口太大有几率把内容挤到窗口外面去，应该是RemNote窗口位置判定的问题，暂时无解。缩小窗口宽度（内容和窗口的`vw`值）可以一定程度上缓解这个问题，但是也会导致显示内容减少，需要取舍~~（目前是 Version 1.7.2-beta，好像是解决了，以前的版本不确定，高/宽通过 vh/vw 调整）
> 2. 对于日期的引用显示存在问题（hover显示正常），应该是因为日期的引用比普通的引用多了一个日期选择的模块 `date-picker` ，导致元素相对位置改变造成的，暂时无解

CSS：

```css
/* 弹出的左侧菜单按钮放到上面，加上边框 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden{
	position: absolute;
	border:1px solid #E7E7EF;
	padding-bottom:0px;
}


/* 给这些按钮留出空间 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.max-h-full.w-96{
	padding-top:18px;
}

/* 不想要的按钮全部隐藏 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(1), 
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(2), 
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(3), 
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(4), 
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(5), 
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(6), 
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(7){
	display:none;
}

/* 减小这两个按钮的外间距 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(8) .p-2, body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(9) .p-2{
	padding:0;
}

/* 重设一下这两个按钮的大小 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(8), body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(9){
	height:24px;
	width:160px;
}

/* 把第二个按钮硬放到上面去和第一个按钮并排 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden > div:nth-child(9){
	position:absolute;
	top:0;
	right:0;
}

/* 给按钮留出纵向空间 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.w-\[300px\].border-solid.border-0.border-r.border-divider.overflow-y-auto.overflow-x-hidden{
	width:320px;
}

/* 标题 */
body > div > div > div.relative.max-w-\[285px\].p-2.overflow-y-auto.font-semibold.border-0.border-b.border-solid.popup-menu__item--static.text-text.border-divider.max-h-20{
	max-width:100%;
	border:none;
	color:#0231BF;
	font-size:1.5em;
}

/* 整个窗口 */
body > div > div{
    width:70vw;
}

/* 内容 */
body > div > div > div.relative.flex.max-h-\[40vh\] > div.max-h-full.w-96{
	width:70vw;
}
body > div > div > div.relative.flex.max-h-\[40vh\]{
	max-height:70vh;
}

/* link 内容*/
.w-\[324px\] {
    width: 70vw;
}
```



## 避免图片比例改变

> 一些图片插入后显示的比例会被改变，是什么原因忘了，反正用下面的 CSS 可以修复（from[@yoyooyooo](https://github.com/yoyooyooo)）

CSS：

```css
.image-node {
  height: unset;
}
.RichTextViewer  > .inline-block > .inline-block,
.EditorContainer .inline-block[data-slate-node="element"] > .inline-block {
    height: unset !important;
    max-height: unset !important;
}
```



## 对于一些效果类标签的处理方式

> 由于 RemNote 所提供的文本格式较少，为了满足特定需求，我们通常会使用 CSS 来丰富文本的呈现形式，在使用标签生效的 CSS 时会产生一个问题：即标签占位问题。这些标签只是为了给这个 Rem 提供某种样式效果而做的标记，并不包含任何有效信息。
>
> 这里提供一种解决方案：在未聚焦时隐藏标签，在聚焦时显示标签。以标签 `blockquote` 为例

```css
[data-rem-tags~="blockquote"] .rem-container--focused .hierarchy-editor__tag-bar__tag  {display:inline!important;}
[data-rem-tags~="blockquote"] .hierarchy-editor__tag-bar__tag  {display:none!important;}
```

> ❗注意：这类针对标签本身起作用的 CSS 会对被标记的 Rem 的所有标签生效，而不是只对那个标签起作用



💡其他处理方法：收缩标签，hover 时展开；保留一个`x`，隐藏标签文字；……



## 别名显示样式修改

> [在预览和引用 portal 中隐藏别名 alias](#在预览和引用 portal 中隐藏别名 alias) 挺好的，但是别名是含有一些信息的，不是很想把它舍弃

从 [RemNote Library](https://hannesfrank.github.io/remnote-library/#/library) 里的 Inline Pills List 抄来的想法，把别名的显示做了改造，放在了同一行

![image-20211211182653025](img/image-20211211182653025.png)

CSS 如下：

```css

/* 文档里里隐藏 alias 引用*/
.TreeNode .rem[data-rem-tags~="aliases"] {
	display:none!important;
}  

/* 在 preview 窗口里隐藏 alias 引用 */
#document-hover-preview__popup .tree-node-container .rem[data-rem-tags~="aliases"] {
	display : none!important;
}

/* 别名字号小一点 */
[data-rem-container-tags~="aliases"] {font-size:0.7rem;}

/* 隐藏项目符号 */
[data-rem-container-tags~="aliases"] .rem-bullet__number{display:none;}

/* 隐藏 powerup 图标*/
[data-rem-container-tags~="aliases"] .rem-powerup-icon{display:none;}



 /* 加一个小符号，非必须，个人偏好了属于是
 如果没有别名，但是存在一个 aliass 引用的话，它会独占一行
 如果把别名折叠了，在 preview 窗口里也会独占一行，我一般不折叠  
.tree-node-container[data-rem-container-tags~="aliases"] > .TreeNode:before{
	content:'🔹';
	font-size:1.25rem;}*/

/* 别名 flex 排布 */
.tree-node-container[data-rem-container-tags~="aliases"] > .TreeNode{
    display: flex;
    flex-wrap: wrap;
    
    /* 往左边推一点（这会导致在zoom in里的那个alias引用和下面的别名齐平） 
    position:relative;
    right:24px;*/
}

/* 加个圆角边框 */
.tree-node-container[data-rem-container-tags~="aliases"] > .TreeNode .rem-text{
	border:1.5px rgba(80,108,247,0.6) solid;
	border-radius:999px;
	
	/* 留位置给前面的6个点，别名通常不会很多，空间可以宽一点 */
	margin-right: 30px;
}
.tree-node-container[data-rem-container-tags~="aliases"]
    > .TreeNode
    > .tree-node-container
    .rem-text {
    padding-left: 5px;
    padding-right: 5px;
    font-weight:bold;
    color:#2156DB;
    opacity:0.8;
}
```



frank 前几天给出了别的方案：https://forum.remnote.io/t/declutter-aliases-show-them-only-when-needed-post-6-has-latest-snippet-for-version-1-4/2854/13  （CSS 代码点三角形展开就有了）

![image-20211211191702046](img/image-20211211191702046.png)

这里给出 CSS 并集，顺便做个简单注释👇

```css
/* 让别名横向排列 */
[data-rem-container-tags~="aliases"] > .TreeNode {
  display: flex;
  flex-wrap: wrap;
}

/* 隐藏别名前面的序号 */
[data-rem-container-tags~="aliases"] > .TreeNode > .tree-node-container > .tree-node--parent .rem-bullet__number > div { display: none; }

/* 隐藏 powerup 图标*/
[data-rem-container-tags~="aliases"] > .TreeNode .rem-powerup-icon svg {
  display: none!important;
}

/* 添加新图标 */
[data-rem-container-tags~="aliases"] > .TreeNode .rem-powerup-icon::before {
  display: block;
  width: 18px;
  height: 24px;
  content: "";
  background-size: contain;
  background-position: center;
  background-repeat: no-repeat;
  background-image: url("data:image/svg+xml; utf8, <svg fill='%23444' xmlns='http://www.w3.org/2000/svg'  viewBox='-2 -1 20 20'><path d='M2.92 6.80688C3.68 6.80688 4.36 6.50688 4.88 6.03688L9.09 8.29688C9.04 8.52688 9 8.75688 9 8.99688C9 9.23688 9.04 9.46688 9.09 9.69688L5.04 12.31C4.5 11.81 3.79 11.5 3 11.5C1.34 11.5 0 12.84 0 14.5C0 16.16 1.34 17.5 3 17.5C4.66 17.5 6 16.16 6 14.5C6 14.26 5.96 14.03 5.91 13.8L9.96 11.1869C10.5 11.6869 11.21 11.9969 12 11.9969C13.66 11.9969 15 10.6569 15 8.99688C15 7.33688 13.66 5.99688 12 5.99688C11.21 5.99688 10.5 6.30688 9.96 6.80688L5.76 4.53688C5.81 4.32688 5.84 4.10688 5.84 3.88688C5.84 2.27688 4.53 0.9669 2.92 0.9669C1.31 0.9669 0 2.27688 0 3.88688C0 5.49688 1.31 6.80688 2.92 6.80688ZM3 15.5C2.45 15.5 2 15.05 2 14.5C2 13.95 2.45 13.5 3 13.5C3.55 13.5 4 13.95 4 14.5C4 15.05 3.55 15.5 3 15.5ZM12 7.99688C12.55 7.99688 13 8.44688 13 8.99688C13 9.54688 12.55 9.99688 12 9.99688C11.45 9.99688 11 9.54688 11 8.99688C11 8.44688 11.45 7.99688 12 7.99688ZM2.92 2.8669C3.47 2.8669 3.92 3.31688 3.92 3.86688C3.92 4.41688 3.47 4.86688 2.92 4.86688C2.37 4.86688 1.92 4.41688 1.92 3.86688C1.92 3.31688 2.37 2.8669 2.92 2.8669Z'></path><rect x='8.5' y='5.5' width='7' height='7' rx='3.5'></rect></svg>");
}
```

# CSS 片段（Version 1.4 前）

## 通过 CSS Tag 修改单个 Rem 的文本样式

以下示例代码对单个 Rem 进行了字体的样式修改

![img](img/CaKVISqglMCyWT_0IdvFBw)

CSS如下：

``` css
[data-rem-container-tags~="text-style"] > div:first-child .rem-text > div {         
    text-align:center;          
    font-size:40px;         
    font-family:宋体;  
    font-weight:bold; 
}
```

更多样式自行探索。

> **💡补充：**
>
> 仔细观察这段代码和示例图片就会发现，**Tag名**（Text
> Style）**和代码中的名称**（text-style）**是不一致的**，目前发现的规则如下：
>
> 1.  代码内的字母必须全部为小写
> 2.  对应Tag名中的空格用连字符（减号）代替
> 3.  好像还有一个，忘了，待补充 \#TODO

## 通过 CSS Tag 为当前 Rem 添加删除线

![img](img/lX6UQ4pltgdamhUvhCMMeA)

CSS：

``` css
.rem[data-rem-tags~="linethrough"]{
    color: #ccc;
    text-decoration-line: line-through;
}
```

## 修改公式输入窗口大小

> 默认的公式输入窗口过小，公式稍微长一点就难以查看。因此需要加大公式输入窗口大小

```css
.rich-text-editor__popup-text-editor-latex {
  width: 600px;
  height: 200px;
  position: relative;
  }

.rich-text-editor__popup-text-editor__input__latex {
  box-sizing: border-box;
  height: 100%;
}
.latex-node__tex--focused-inline, .katex, .katex-html {
  display: inline-block;
}
```



## 修改复习窗口大小

> 原本的复习窗口即使放大了也太小，从论坛找到一个，改小了一点

![img](img/ZDBrT6paMFl_lXk9pQWivw)

CSS：

``` css
.QueueDesktop .Queue--big {
    height: calc(100vh - 200px);
    width: calc(100vw - 700px);
    max-height: unset;
    position: relative;
    display: flex;
    flex-direction: column;
}

.QueueDesktop .Queue--big .spacedRepetition,
.QueueDesktop .Queue--big .spacedRepetition #spacedRepetitionContent {
    width: 100%;
    height: 100%;
    max-width: unset;
    max-height: unset;
}
```

## 修改复习窗口文本样式

修改内容：

1. 增大展示窗口和回答窗口的字体大小
2. 修改修正提示的高亮颜色
3. 增大下划线间距

默认：

![image-20210515092733100](img/image-20210515092733100.png)

修改后：

![image-20210515092315074](img/image-20210515092315074.png)

CSS：

```css
/* 上面展示的文本 */
.spacedRepetition .spaced-repetition__prompt .indented-rem {
    font-size: 1.02em;/* 稍微修改就差别很大，具体原因不明 */
}

/* 回答窗口文本 */
#QueueTypeAnswerBoxContainer #QueueTypeAnswerBox {
    font-size: 1.5em;
}

/* 回答窗口修正提示文本-增加 */
#QueueTypeAnswerBoxContainer #QueueTypeAnswerBox ins {
    background-color: #ACF2BD;
    text-underline-position: under; 
}

/* 回答窗口修正提示文本-删除 */
#QueueTypeAnswerBoxContainer #QueueTypeAnswerBox del {
    background-color: #FDB8C0;
}
```

> **💡**：可以直接使用 `text-decoration-line: none;` 隐藏下划线和删除线



## 修改预览窗口的文本样式

预览窗口文字大小修改👇

```css
/* 文字 */
#document-hover-preview{
font-size:1em;
}

/* 公式 */
#document-hover-preview .katex-html {
    font-size: 1.5em;
}
```

## 修改预览窗口中回答的文本样式

> 为了使所引用的 Rem 的解释性内容更加醒目，可能需要修改回答的显示效果



默认样式👇

![image-20210720233513803](img/image-20210720233513803.png)

修改后👇

![image-20210720233654335](img/image-20210720233654335.png)



CSS:

> `\A` 是换行符；用箭号或是其他符号皆可（emoji 也行）；冒号`:`暂时没有隐藏的方法
>
> **🔖ps**：箭头换成小灯泡💡也挺好看的

```css
/* 换行符 + 箭号 */
#document-hover-preview__popup .gray:before{
	content: '\A ⇒';
	white-space: pre;
}

/* 文本样式 */
#document-hover-preview__popup .gray{
    color: #008000;
    font-size: 1.25em;
    font-weight:bold;
}
```

> ❗副作用：对预览窗口里的标签中的 gray 也生效，若需要修复使用以下代码段

```css
/* 修复标签里的 gray 也被修改样式的问题 */
.hierarchy-editor__tag-bar .gray:before{
	content: ''!important;
}
.hierarchy-editor__tag-bar .gray{
	color: #646464!important;
    font-size: 1em!important;
    font-weight:normal!important;
}
```



> 💡补充一点，图中可以看到，前面的问题部分文本是加粗的，所以也可以对前面的文本做出自定义，效果如下

![image-20211012163921180](img/image-20211012163921180.png)

👆这里只改动了字体颜色，没有做换行处理，需要换行的，之前提供的 CSS 依然可用，上图这种效果的 CSS 如下

```css
/* 问题文本 */
#document-hover-preview__popup .bold{
	color:#2156DB;
    font-size: 1rem;
	/* 不需要加粗可以设成字重 400 */
	/* font-weight:400; */
}
/* 换行符 + 灯泡 */
/*#document-hover-preview__popup .gray:before{
	content: '\A💡:';
	white-space: pre;
}*/
/* 回答文本 */
#document-hover-preview__popup .gray{
    color: #008000;
    font-size: 1rem;
    font-weight:bold;
}

/* 修复标签里的 gray 也被修改的问题。这个是什么效果我也忘了，好像没用了，1.5版本之后我关了 */
.hierarchy-editor__tag-bar .gray:before{
	content: ''!important;
}
.hierarchy-editor__tag-bar .gray{
	color: #646464!important;
    font-size: 1em!important;
    font-weight:normal!important;
}
```

> ❗仔细看可以发现，路径里的那个`global active`也变蓝色了，为什么？因为那也是一个加粗，所以**这个效果会对整个路径上所有的加粗文本生效**，这个有点要命，但是还能接受，right？
>
> 但是既然可以把回答换行，现在又能对问题的样式做出修改，那为什么不能把整个问答都换行呢？实际上是可以的。效果如下
>
> ![image-20211012171850649](img/image-20211012171850649.png)
>
> 加上这段代码就行：
>
> ```css
> /* 加粗内容另起一行 */
> #document-hover-preview__popup .bold:before{
> 	content: '\A';
> 	white-space: pre;
> }
> ```
>
> so beautiful, yeah? 实际上我把`global active`的加粗去掉了，现在我们来看看加粗的样子
>
> ![image-20211012172113346](img/image-20211012172113346.png)
>
> 为了更好的说明问题，我还加上了一个加粗文本，一下子就糟糕起来了对吧？
>
> 我的 RemNote 里的文本大量存在各种加粗，所以这个压根没法用
>
> 所以如果你不用加粗或者很少加粗，又希望把问答抽离出来，我觉得这个效果还是蛮好的，否则还是洗洗睡吧，我目前没有任何解决方案

## 修改标签底色

``` css
.hierarchy-editor__tag-bar__tag {             
background-color: #F1F1F1; 
}
```

> **❗副作用**：无法显示标签的**整行高亮**，**行内高亮**不受影响
>
> **🌰例子**：该标签**行内高亮**为**红色**，**整行高亮**为**黄色**👇
>
> ![image-20210416171502824](img/image-20210416171502824.png)
>
> 启用修改标签底色后，标签所带的整行高亮消失，被标签的
> `background-color` 属性覆盖👇
>
> ![image-20210416171251092](img/image-20210416171251092.png)

这里给出一段完整的示例：

```css
 /* 标签黑色文字 */
.hierarchy-editor__tag-bar span {
    color: black;
}

/* 保留彩色Tag颜色 */
.hierarchy-editor__tag-bar .highlight-color--red {
    background-color: #ffdfe0;
    color: black;
}

.hierarchy-editor__tag-bar .highlight-color--orange {
    background-color: #f5cda8;
    color: black;
}

.hierarchy-editor__tag-bar .highlight-color--yellow {
    background-color: #faf5bf;
    color: black;
}

.hierarchy-editor__tag-bar .highlight-color--green {
    background-color: #bee6bd;
    color: black;
}

.hierarchy-editor__tag-bar .highlight-color--blue {
    background-color: #d0d9fb;
    color: black;
}

.hierarchy-editor__tag-bar .highlight-color--purple {
    background-color: #d9cce9;
    color: black;
}
```



## 隐藏标签的"X"

移动到标签上时显示

``` css
/* 隐藏标签的X */
.hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete {display: none}
.hierarchy-editor__tag-bar__tag:hover .hierarchy-editor__tag-bar__tag__delete {display: inline}
```



> 💡多出两个小间隔，好像是 1.4 版本新加的，如果觉得碍眼可以去掉

```css
/* 这个是标签最左侧的间隔 */
.pl-2{
	padding-left:0;
}
/* 这个是 X 左边的间隔*/
.ml-1{
	margin-left:0;
}
```



## 修改 Rem 文本样式

![img](img/-s8WZEqiAn0AJH3tgbrj3A)

CSS：

``` css
/* 界面字体基准大小 */
body {font-size:1em;}

/* 普通 Rem 文本*/
.rem-text {
    font-size:1.25em;
}

/* H1 一级标题 */
.rem-header--1 {
    background:transparent;
    font-size:2em;
}
/* H1 一级标题下画条灰色线 */
.rem-header--1:after {
    content:'';
    display:block;
    width:97%;
    margin-top:-5px;
    border-bottom:1px solid #eee;
}
/* H2 二级标题 */
.rem-header--2 {
    font-size:1.75em;
}
/* H3 三级标题 */
.rem-header--3 {
    font-size:1.5em;
}
```

> **💡补充**：如有需要，可添加 `line-height` 属性调整行间距，添加
> `font-family` 为不同样式设置不同字体。



## 修改闪卡（Cards）问题和回答的文本样式

![image-20210703180122776](img/image-20210703180122776.png)



> 图中修改的样式为将问题改为红色、回答改成绿色
>
> 以下 CSS 提供了回答和问题对应的 CSS 代码块，具体文本样式请自行定义
>
> （前面的图标是 [RemNote Library](https://hannesfrank.github.io/remnote-library/#/library) 的 **Rem Type and Practice Direction** 样式效果）



```css
.rem-container--concept-rem-type .concept_rem_type {
	color : red;
}
.rem-container--concept-rem-type .rem-text {
    color : green;
}

.rem-container--descriptor-rem-type .descriptor_rem_type {
	color : red;
}
.rem-container--descriptor-rem-type .rem-text {
    color : green;
}

.rem-container--question-rem-type .question_rem_type {
	color : red;
}
.rem-container--question-rem-type .rem-text {
    color : green;
}
```

> ❗注意一点，观察以上代码段可知，修改回答（也就是后半部分文字）的方式是直接修改 `.rem-text`，也就是 rem 的文本样式
>
> 这种方式产生的问题是，对于普通的concept/descriptor/question，而不是闪卡形式的 rem，都会变成后面那半的效果，如示例中的绿色文字

## 修改高亮颜色

> 虽然在配置 CSS
> 时我们发现高亮都是有对应的颜色名的（`red`、`orange`、`yellow`、`blue`、`green`、`purple`），但在悬浮的选择窗口中会根据实际配置的
> `background-color` 属性所对应的颜色显示，名称统一是
> `Highlight`，所以不用担心出现选择错颜色的问题
>
> ![img](img/2T7rUbEiylbTc2O51B12GQ)

### 更浅的高亮颜色（加圆角）

![img](img/qaMc9Thi4DMx_EccJo1JaQ)

CSS：

``` css
.highlight-color--red {
background-color: #feeeed;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--orange {
background-color: #ffecca;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--yellow {
background-color: #ffffb7;
padding: 0px 5px;
border-radius: 10px;
    }
.highlight-color--blue {
background-color: #e7fbff;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--green {
background-color: #eafcd2;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--purple {
background-color: #f4ecff;
padding: 0px 5px;
border-radius: 10px;
    }

.rem-text {
padding-left: 20px!important;
    }
```

### 更深的高亮颜色（加圆角）

![img](img/CV_dYfCxi3pHL5fTs4-P3w)

CSS：

``` css
.highlight-color--red {
background-color: #ffb6b6;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--orange {
background-color: #ffd9b6;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--yellow {
background-color: #fffab6;
padding: 0px 5px;
border-radius: 10px;
    }
.highlight-color--blue {
background-color: #b6e9ff;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--green {
background-color: #cdffb6;
padding: 0px 5px;
border-radius: 10px;
    }

.highlight-color--purple {
background-color: #bab6ff;
padding: 0px 5px;
border-radius: 10px;
    }

.rem-text {
padding-left: 20px!important;
    }
```



## 修改高亮样式效果为彩色下划线

![colorful-underline](img/colorful-underline.gif)

> **💡**如图所示，光标聚焦的当前行高亮会恢复全高，具体原因不明，把 CSS 里的 `,
> .highlight-color--颜色>span` 删掉就可以解决，个人觉得有一定的实用性，因此予以保留。

Code：

```css
/* 清除高亮背景色*/

.highlight-color--red,
.highlight-color--orange,
.highlight-color--yellow,
.highlight-color--green,
.highlight-color--blue,
.highlight-color--purple {
    background-color: transparent;
    border-radius: 5px;
    background-position: 0 100%;
    background-size: 100% 35%;
    background-repeat: no-repeat;
}


/* 文字彩色下划线 */

.highlight-color--red,
.highlight-color--red>span{
    background-image: linear-gradient(var(--highlight-underline-color-red), var(--highlight-underline-color-red));
}

.highlight-color--orange,
.highlight-color--orange>span {
    background-image: linear-gradient(var(--highlight-underline-color-orange), var(--highlight-underline-color-orange));
}

.highlight-color--yellow,
.highlight-color--yellow>span {
    background-image: linear-gradient(var(--highlight-underline-color-yellow), var(--highlight-underline-color-yellow));
}

.highlight-color--green,
.highlight-color--green>span {
    background-image: linear-gradient(var(--highlight-underline-color-green), var(--highlight-underline-color-green));
}

.highlight-color--blue,
.highlight-color--blue>span {
    background-image: linear-gradient(var(--highlight-underline-color-blue), var(--highlight-underline-color-blue));
}

.highlight-color--purple,
.highlight-color--purple>span {
    background-image: linear-gradient(var(--highlight-underline-color-purple), var(--highlight-underline-color-purple));
}


/* 文本选中悬浮窗口加“A” */

body>div.rich-text-editor__selected-text-menu>div>span:nth-child(11)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(12)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(13)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(14)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(15)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(16)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(17)>span::before {
    content: "A";
    font-size: 1.25em;
}


/* “···”悬浮窗口加“A” */

.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(1)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(2)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(3)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(4)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(5)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(6)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(7)>span::before {
    content: "A";
    font-size: 1.25em;
}


/* Rem中 pdf引用的高亮颜色 */

.highlight-color--red .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-red);
}

.highlight-color--orange .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-orange);
}

.highlight-color--yellow .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-yellow);
}

.highlight-color--green .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-green);
}

.highlight-color--blue .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-blue);
}

.highlight-color--purple .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-purple);
}


/* pdf内 高亮颜色 */

.pdf-viewer__highlight-container--red .Highlight__part {
    background-color: var(--highlight-background-color-red);
}

.pdf-viewer__highlight-container--orange .Highlight__part {
    background-color: var(--highlight-background-color-orange);
}

.pdf-viewer__highlight-container--yellow .Highlight__part {
    background-color: var(--highlight-background-color-yellow);
}

.pdf-viewer__highlight-container--green .Highlight__part {
    background-color: var(--highlight-background-color-green);
}

.pdf-viewer__highlight-container--blue .Highlight__part {
    background-color: var(--highlight-background-color-blue);
}

.pdf-viewer__highlight-container--purple .Highlight__part {
    background-color: var(--highlight-background-color-purple);
}


/* pdf内 悬浮窗显示颜色 */

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(4)>span {
    background: var(--highlight-background-color-red);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(5)>span {
    background: var(--highlight-background-color-orange);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(6)>span {
    background: var(--highlight-background-color-yellow);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(7)>span {
    background: var(--highlight-background-color-green);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(8)>span {
    background: var(--highlight-background-color-blue);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(9)>span {
    background: var(--highlight-background-color-purple);
}
```

Customization：

```css
:root {
    /* 文本颜色 */
    --highlight-underline-color-red: #FCD6D4;
    --highlight-underline-color-orange: #FFBF52;
    --highlight-underline-color-yellow: #FFE21D;
    --highlight-underline-color-green: #D3FAA3;
    --highlight-underline-color-blue: #CCF6FF;
    --highlight-underline-color-purple: #E4D1FF;
    
    /* pdf高亮背景色 */
    --highlight-background-color-red: #feeeed;
    --highlight-background-color-orange: #ffecca;
    --highlight-background-color-yellow: #ffffb7;
    --highlight-background-color-green: #e7fbff;
    --highlight-background-color-blue: #eafcd2;
    --highlight-background-color-purple: #f4ecff;
    
    /* 系统默认高亮色👇 */
    /*
    --highlight-background-color-red: #ffdfe0;
    --highlight-background-color-orange: #f5cda8;
    --highlight-background-color-yellow: #faf5bf;
    --highlight-background-color-green: #bee6bd;
    --highlight-background-color-blue: #d0d9fb;
    --highlight-background-color-purple: #d9cce9;
    */
}
```

为了风格统一，这里给出灰色的下划线方案（由于高亮和下划线还是有区别的，并不是十分建议使用）：

```css
/* 下划线 */
.underline {
	/* 隐藏默认下划线*/
    text-decoration-line: none;

    background-color: transparent;
    border-radius: 5px;
    background-position: 0 100%;
    background-size: 100% 35%;
    background-repeat: no-repeat;
    background-image: linear-gradient(#ccc,#ccc);
} 
```

> **💡**若有需要，可以配合 [修改标签底色](#修改标签底色) 使用

## 修改高亮颜色为渐变色

![image-20210512235924010](img/image-20210512235924010.png)

Code：

```css
/* 清除高亮背景色*/

.highlight-color--red,
.highlight-color--orange,
.highlight-color--yellow,
.highlight-color--green,
.highlight-color--blue,
.highlight-color--purple {
    background-color: transparent;
    border-radius: 5px;
    background-position: 0 100%;
    background-size: 100% 70%;
    background-repeat: no-repeat;
}


/* 文字彩色下划线 */

.highlight-color--red,
.highlight-color--red>span {
    background-image: linear-gradient(white, var(--highlight-underline-color-red));
}

.highlight-color--orange,
.highlight-color--orange>span {
    background-image: linear-gradient(white, var(--highlight-underline-color-orange));
}

.highlight-color--yellow,
.highlight-color--yellow>span {
    background-image: linear-gradient(white, var(--highlight-underline-color-yellow));
}

.highlight-color--green,
.highlight-color--green>span {
    background-image: linear-gradient(white, var(--highlight-underline-color-green));
}

.highlight-color--blue,
.highlight-color--blue>span {
    background-image: linear-gradient(white, var(--highlight-underline-color-blue));
}

.highlight-color--purple,
.highlight-color--purple>span {
    background-image: linear-gradient(white, var(--highlight-underline-color-purple));
}


/* 文本选中悬浮窗口加“A” */

body>div.rich-text-editor__selected-text-menu>div>span:nth-child(11)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(12)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(13)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(14)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(15)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(16)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(17)>span::before {
    content: "A";
    font-size: 1.25em;
}


/* “···”悬浮窗口加“A” */

.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(1)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(2)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(3)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(4)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(5)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(6)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(7)>span::before {
    content: "A";
    font-size: 1.25em;
}


/* Rem中 pdf引用的高亮颜色 */

.highlight-color--red .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-red);
}

.highlight-color--orange .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-orange);
}

.highlight-color--yellow .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-yellow);
}

.highlight-color--green .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-green);
}

.highlight-color--blue .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-blue);
}

.highlight-color--purple .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-purple);
}


/* pdf内 高亮颜色 */

.pdf-viewer__highlight-container--red .Highlight__part {
    background-color: var(--highlight-background-color-red);
}

.pdf-viewer__highlight-container--orange .Highlight__part {
    background-color: var(--highlight-background-color-orange);
}

.pdf-viewer__highlight-container--yellow .Highlight__part {
    background-color: var(--highlight-background-color-yellow);
}

.pdf-viewer__highlight-container--green .Highlight__part {
    background-color: var(--highlight-background-color-green);
}

.pdf-viewer__highlight-container--blue .Highlight__part {
    background-color: var(--highlight-background-color-blue);
}

.pdf-viewer__highlight-container--purple .Highlight__part {
    background-color: var(--highlight-background-color-purple);
}


/* pdf内 悬浮窗显示颜色 */

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(4)>span {
    background: var(--highlight-background-color-red);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(5)>span {
    background: var(--highlight-background-color-orange);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(6)>span {
    background: var(--highlight-background-color-yellow);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(7)>span {
    background: var(--highlight-background-color-green);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(8)>span {
    background: var(--highlight-background-color-blue);
}

.rich-text-editor__selected-text-menu__doc-options>span:nth-child(9)>span {
    background: var(--highlight-background-color-purple);
}
```

Customization：

```css
:root {
    /* 文本颜色 */
    --highlight-underline-color-red: #FCD6D4;
    --highlight-underline-color-orange: #FFBF52;
    --highlight-underline-color-yellow: #FFE21D;
    --highlight-underline-color-green: #D3FAA3;
    --highlight-underline-color-blue: #CCF6FF;
    --highlight-underline-color-purple: #E4D1FF;

    /* pdf高亮背景色 */
    --highlight-background-color-red: #feeeed;
    --highlight-background-color-orange: #ffecca;
    --highlight-background-color-yellow: #ffffb7;
    --highlight-background-color-green: #e7fbff;
    --highlight-background-color-blue: #eafcd2;
    --highlight-background-color-purple: #f4ecff;
    
    /* 系统默认高亮色👇 */
    /*     --highlight-background-color-red: #ffdfe0;     --highlight-background-color-orange: #f5cda8;     --highlight-background-color-yellow: #faf5bf;     --highlight-background-color-green: #bee6bd;     --highlight-background-color-blue: #d0d9fb;     --highlight-background-color-purple: #d9cce9;     */
} 
```

为了风格统一，这里给出下划线的灰色方案（由于高亮和下划线还是有区别的，并不是十分建议使用）：

```css
/* 下划线 */

.underline {
    /* 隐藏默认下划线*/
    text-decoration-line: none;
    background-color: transparent;
    border-radius: 5px;
    background-position: 0 100%;
    background-size: 100% 70%;
    background-repeat: no-repeat;
    background-image: linear-gradient(white, #ccc);
}
```

> **💡**若有需要，可以配合 [修改标签底色](#修改标签底色) 使用

## 修改高亮样式效果为改变文本颜色 v1

> 建议从 `v1.0` 开始看文字部分，跳过代码部分，看到 `v3.0`
> 会有更清晰的了解。
>
> 也可以直接看 `v2.0`，再用 `v3.0` 的修正代码。（花费时间都差不多）

设置高亮时，显示为改变文本颜色**而不是**设置高亮标记（幕布的用户应该比较习惯这种给字体变颜色的样式）

![img](img/4-NGLsT9jFro6jIQAqCLig)

CSS：

``` css
.highlight-color--red {
background-color: transparent;
color:#c00000;
 }

.highlight-color--orange {
background-color: transparent;
color:#f15a22;
}

.highlight-color--yellow {
background-color: transparent;
color:#ffd400;
    }
.highlight-color--blue {
background-color: transparent;
color:#009ad6;
    }

.highlight-color--green {
background-color: transparent;
color:#1d953f;
    }

.highlight-color--purple {
background-color: transparent;
color:#8552a1;
    }
```

> **💡可选：**highlight高亮一共六种颜色（算上引用quote就有7种）如果不是需要这么多种字体颜色，可以留下几种高亮。\
> 比如前四种用作字体颜色（红、黄、蓝、绿）后两种颜色留给高亮（明黄、浅紫）\
> 甚至可以把最后一种颜色配成**浅灰色**，用作**注释**性质的用途

> **❗副作用**：悬浮栏的颜色通过属性 `background-color`
> 识别，所以如果将**高亮替换成文本颜色**，将**无法正常显示颜色**👇，**暂时没有解决方案**。
>
> ![img](img/z87R6CW1oRWms-aue2Ienw)

> **💡该效果可以和自定义的高亮颜色同时生效**
>
> 如果加上自定义颜色👇（如果保留高亮，悬浮窗显示的颜色为高亮底色）
>
> ![img](img/6enafV4uKmgd98iqMmbv0g)

## 修改高亮样式效果为改变文本颜色 v2

> **🐛修正内容**：悬浮窗显示效果修正
>
> ![image-20210416205106242](img/image-20210416205106242.png)
>
> **💡**随着这一效果的修正，另外一个样式 [牺牲一种高亮颜色，获得一个删除线样式](#牺牲一种高亮颜色获得一个删除线样式) 的缺陷也得以解决

> **❗未解决问题**：
>
> 1.  **pdf 内**引用内容背景色为**默认颜色**（无法自定义）
> 2.  **pdf 外**引用内容背景色**缺失**（透明）
>
> ![image-20210416205631923](img/image-20210416205631923.png)

**效果展示**：

![image-20210416210739877](img/image-20210416210739877.png)

![image-20210416211052389](img/image-20210416211052389.png)

> **💡提醒：**修改 `Customization` 进行颜色自定义

**Code**：

``` css
/* 清除高亮背景色*/
.highlight-color--red,
.highlight-color--orange,
.highlight-color--yellow,
.highlight-color--green,
.highlight-color--blue,
.highlight-color--purple 
{
    background-color:transparent;
    }

/* 标签加个外框 */
.hierarchy-editor__tag-bar__tag {
    border:1px solid #ddd;
    }

/* 文字颜色 */
.highlight-color--red, .highlight-color--red>span {
   color: var(--highlight-text-color-red);
   }

.highlight-color--orange, .highlight-color--orange>span {
   color: var(--highlight-text-color-orange);
   }

.highlight-color--yellow, .highlight-color--yellow>span {
   color: var(--highlight-text-color-yellow);
   }

.highlight-color--green, .highlight-color--green>span {
   color: var(--highlight-text-color-green);
   }

.highlight-color--blue, .highlight-color--blue>span {
   color: var(--highlight-text-color-blue);
   }

.highlight-color--purple, .highlight-color--purple>span {
   color: var(--highlight-text-color-purple);
   }

/* 文本选中悬浮窗口加“A” */
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(11)>span::before, 
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(12)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(13)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(14)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(15)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(16)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(17)>span::before {
   content: "A";
   font-size:1.25em;
   }

/* “···”悬浮窗口加“A” */
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(1)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(2)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(3)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(4)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(5)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(6)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(7)>span::before {
   content: "A";
   font-size:1.25em;
   }

/* 修正pdf内高亮 */
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(4)>span {
background:#ffdfe0;   }
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(5)>span {
background:#f5cda8;   } 
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(6)>span {
background:#faf5bf;   } 
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(7)>span {
background:#bee6bd;   } 
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(8)>span {
background:#d0d9fb;   } 
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(9)>span {
background:#d9cce9;   } 
```

**Customization**：

``` css
:root {
--highlight-text-color-red: #c00000;
--highlight-text-color-orange: #f15a22;
--highlight-text-color-yellow: #ffd400;
--highlight-text-color-green: #1d953f;
--highlight-text-color-blue: #009ad6;
--highlight-text-color-purple: #8552a1;
}
```

> **💡补充：**使用以下代码段可定制 Tag 标签颜色
>
> ``` css
> /* 标签黑色文字 */
> .hierarchy-editor__tag-bar span {
>     color: black;
> }
>
> /* 保留彩色Tag颜色 */
> .hierarchy-editor__tag-bar .highlight-color--red {
>     background-color: #ffdfe0;
>     color: black;
> }
> .hierarchy-editor__tag-bar .highlight-color--orange {
>     background-color: #f5cda8;
>     color: black;
> }
> .hierarchy-editor__tag-bar .highlight-color--yellow {
>     background-color: #faf5bf;
>     color: black;
> }
> .hierarchy-editor__tag-bar .highlight-color--green {
>     background-color: #bee6bd;
>     color: black;
> }
> .hierarchy-editor__tag-bar .highlight-color--blue {
>     background-color: #d0d9fb;
>     color: black;
> }
> .hierarchy-editor__tag-bar .highlight-color--purple {
>     background-color: #d9cce9;
>     color: black;
> }
> ```
>
> **演示效果**：![image-20210416220449858](img/image-20210416220449858.png)

## 修改高亮样式效果为改变文本颜色 v3

> **🐛修正内容**：`v2.0` 中 pdf 内外背景色缺失问题
>
> ![image-20210417225944256](img/image-20210417225944256-1618671604034.png)
>
> **💡提醒**：未提及的内容请从 `v1.0` 开始看，这里只给出修正后完整代码。
>
> **另：**需要定制 Tag 标签颜色请看 `v2.0`
> 后面的补充部分，这里不再重复给出代码块。

**Code**：

``` css
/* 清除高亮背景色*/
.highlight-color--red,
.highlight-color--orange,
.highlight-color--yellow,
.highlight-color--green,
.highlight-color--blue,
.highlight-color--purple 
{
    background-color:transparent;
    }

/* 标签加个外框 */
.hierarchy-editor__tag-bar__tag {
    border:1px solid #ddd;
    }

/* 文字颜色 */
.highlight-color--red, .highlight-color--red>span {
   color: var(--highlight-text-color-red);
   }
.highlight-color--orange, .highlight-color--orange>span {
   color: var(--highlight-text-color-orange);
   }
.highlight-color--yellow, .highlight-color--yellow>span {
   color: var(--highlight-text-color-yellow);
   }

.highlight-color--green, .highlight-color--green>span {
   color: var(--highlight-text-color-green);
   }
.highlight-color--blue, .highlight-color--blue>span {
   color: var(--highlight-text-color-blue);
   }
.highlight-color--purple, .highlight-color--purple>span {
   color: var(--highlight-text-color-purple);
   }

/* 文本选中悬浮窗口加“A” */
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(11)>span::before, 
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(12)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(13)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(14)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(15)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(16)>span::before,
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(17)>span::before {
   content: "A";
   font-size:1.25em;
   }

/* “···”悬浮窗口加“A” */
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(1)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(2)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(3)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(4)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(5)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(6)>span::before,
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(7)>span::before {
   content: "A";
   font-size:1.25em;
   }


/* Rem中 pdf引用的高亮颜色 */
.highlight-color--red .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-red);
}
.highlight-color--orange .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-orange);
}
.highlight-color--yellow .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-yellow);
}
.highlight-color--green .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-green);
}
.highlight-color--blue .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-blue);
}
.highlight-color--purple .rem-reference--pdf-highlight {
    background-color: var(--highlight-background-color-purple);
}

/* pdf内 高亮颜色 */
.pdf-viewer__highlight-container--red .Highlight__part {
    background-color: var(--highlight-background-color-red);
}
.pdf-viewer__highlight-container--orange .Highlight__part {
    background-color: var(--highlight-background-color-orange);
}
.pdf-viewer__highlight-container--yellow .Highlight__part {
    background-color: var(--highlight-background-color-yellow);
}
.pdf-viewer__highlight-container--green .Highlight__part {
    background-color: var(--highlight-background-color-green);
}
.pdf-viewer__highlight-container--blue .Highlight__part {
    background-color: var(--highlight-background-color-blue);
}
.pdf-viewer__highlight-container--purple .Highlight__part {
    background-color: var(--highlight-background-color-purple);
}

/* pdf内 悬浮窗显示颜色 */
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(4)>span {
background:var(--highlight-background-color-red);   }
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(5)>span {
background:var(--highlight-background-color-orange);   }    
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(6)>span {
background:var(--highlight-background-color-yellow);    }   
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(7)>span {
background:var(--highlight-background-color-green);    }    
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(8)>span {
background:var(--highlight-background-color-blue);    } 
.rich-text-editor__selected-text-menu__doc-options>span:nth-child(9)>span {
background:var(--highlight-background-color-purple);    }   
```

**Customization**：

``` css
:root {
    /* 文本颜色 */
    --highlight-text-color-red: #c00000;
    --highlight-text-color-orange: #f15a22;
    --highlight-text-color-yellow: #ffd400;
    --highlight-text-color-green: #1d953f;
    --highlight-text-color-blue: #009ad6;
    --highlight-text-color-purple: #8552a1;

    /* pdf高亮背景色 */
    --highlight-background-color-red: #feeeed;
    --highlight-background-color-orange: #ffecca;
    --highlight-background-color-yellow: #ffffb7;
    --highlight-background-color-green: #e7fbff;
    --highlight-background-color-blue: #eafcd2;
    --highlight-background-color-purple: #f4ecff;


    /* 系统默认高亮色👇 */
    /*
    --highlight-background-color-red: #ffdfe0;
    --highlight-background-color-orange: #f5cda8;
    --highlight-background-color-yellow: #faf5bf;
    --highlight-background-color-green: #bee6bd;
    --highlight-background-color-blue: #d0d9fb;
    --highlight-background-color-purple: #d9cce9;
    */
    }
```

## 修改标题（H1 H2 H3）为居中

``` css
.rem-header--1{
text-align: center;
}
.rem-header--2{
text-align: center;
}
.rem-header--3{
text-align: center;
}
```

## 修改 Search Portal 的背景为浅浅灰色

![img](img/MsnBHfVONeuwCEpPJVmJ_g)

CSS：

``` css
#hierarchy-editor .isSearchResult {
background-color: #F9F9F9;
border-radius: 5px; 
    }
```

## 缩小 breadcrumbs 触发高度

breadcrumbs 显示范围缩小为 10% 触发后恢复全高 100%

**鼠标放到绿色框上才触发history**，移到红色部分不触发，默认状态下鼠标移到这一溜都会展开整个树形结构
![img](img/RRootmHIpT9Iiy4W6qL5Bw)

CSS：

``` css
/* Reduce the  height of thinking trail to just 10% */
#thinking-trail-history, #thinking-trail-history__container  { 
height: 10%; 
}
/* Upon hover, restore the height back to 100% */
#thinking-trail-history:hover , #thinking-trail-history:hover#thinking-trail-history__container { 
height: inherit; 
}
```

## 修改引用 Quote 的文本样式

![img](img/5LfAb4BmasD2_U4sJA2__g)

CSS：

``` css
.quote{
    color:#0216c9;
    background-color: #f5f5ef; }
```

## 修改滚动条样式（缩小宽度）

![img](img/kFJwhh6dBeMWAWVlNnfW5Q)

CSS：

``` css
 /*scrollbar config*/

/* width */
::-webkit-scrollbar {
  	width:11px;
  	height:11px;
}

/* Handle */
::-webkit-scrollbar-thumb {
  background: #ddd;
  border-radius: 5px;
}

/* Handle on hover */
::-webkit-scrollbar-thumb:hover {
  background: #888;
}
```

## RemNote Library 插件

以下是 RemNote Library
https://hannesfrank.github.io/remnote-library
里几个好用的插件👇

![img](img/ac1hKeP2axEWGmcjZHEXuw)

## 表格样式（Column Table）

> Column Table 在library找不到了，可能是从论坛找的，这里给一份

**测试 Rem：**

![img](img/2QUr8HrjQJ8WgZIhzn2sTg)

**打上Tag后：**

![img](img/hKTo-d2ltV8yX08gUivo6w) CSS：

``` css
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container {
border: 1px solid black;
  }
/* fix collapsing borders */
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-child(n+2) {
border-left: unset;
margin-left: -1px;
  }
/* remove indentation marker */
.tree-node-container[data-rem-container-tags~=column-table] .TreeNode {
border-left: unset !important;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > div:first-child {
border-bottom: 1px solid black;
font-weight: bold;
background-color: rgba(0,0,0,0.05);
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > .TreeNode > .tree-node-container > div:first-child:not(:focus-within) .descriptor_rem_type,
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > .TreeNode > .tree-node-container > div:first-child:not(:focus-within) .separator-symbol {
display: none;
  }
#hierarchy-editor .tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > .TreeNode {
margin-left: 0;
padding-left: 0;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode:not(:hover) .rem-bullet__container {
visibility: hidden;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode {
display: grid;
/* auto jumps when toggling/writing rems */ 
/* grid-template-columns: auto auto auto; */
grid-auto-columns: 1fr;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-of-type(1) {
grid-column: 1;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-of-type(2) {
grid-column: 2;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-of-type(3) {
grid-column: 3;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-of-type(4) {
grid-column: 4;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-of-type(5) {
grid-column: 5;
  }
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-of-type(6) {
grid-column: 6;
  }
```

## Column-Table 修改版，支持标签定义宽距

![img](img/7O1UQiI9j4WDLTuMPofq0w)

CSS：

``` css
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container {
  border: 1px solid black;
}

/* fix collapsing borders */
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container:nth-child(n+2) {
  border-left: unset;
  margin-left: -1px;
}

/* remove indentation marker */
.tree-node-container[data-rem-container-tags~=column-table] .TreeNode {
  border-left: unset !important;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > div:first-child {
  border-bottom: 1px solid black;
  font-weight: bold;
  background-color: rgba(0,0,0,0.05);
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > .TreeNode > .tree-node-container > div:first-child:not(:focus-within) .descriptor_rem_type,
.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > .TreeNode > .tree-node-container > div:first-child:not(:focus-within) .separator-symbol {
  display: none;
}

#hierarchy-editor .tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container > .TreeNode {
  margin-left: 0;
  padding-left: 0;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode:not(:hover) .rem-bullet__container {
  visibility: hidden;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode {
  display: grid;
  /* auto jumps when toggling/writing rems */ 
  grid-template-columns: repeat(12, 1fr);
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col1] {
  grid-column: span 1;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col2] {
  grid-column: span 2;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col3] {
  grid-column: span 3;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col4] {
  grid-column: span 4;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col5] {
  grid-column: span 5;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col6] {
  grid-column: span 6;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col7] {
  grid-column: span 7;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col8] {
  grid-column: span 8;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col9] {
  grid-column: span 9;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col10] {
  grid-column: span 10;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col11] {
  grid-column: span 11;
}

.tree-node-container[data-rem-container-tags~=column-table] > .TreeNode > .tree-node-container[data-rem-container-tags=col12] {
  grid-column: span 12;
}
```

## Codeblock Line Numbers 修改版

> **微调 Codeblock Line Numbers 样式**（灰色分割线、灰色行号）

![image-20210620123625895](img/image-20210620123625895.png)

CSS：

```css
.codeLine {
    counter-increment: codeLineNumber;
}

.codeLine:before {
    position: absolute;
    left: 0px;
    width: 45px;
    box-sizing: border-box;
    padding-right: 5px;
    content: counters(codeLineNumber, ".") " ";
    text-align: right;
    color:#999999;
}

#code-node {
	padding-left: 55px;
    background-color: #f8f8f8;
    border-radius: 3px;
    
    /* 👇添加以下两行获得水平滚动条 */
    overflow:auto;
    white-space:pre;
}

/* Background of number bar */
#code-node:before{
    content: "";
    display: block;
    position: absolute;
    left: 0;
    top: 0;
    bottom: 0;
    background-color: #f8f8f8;;
    border-radius: 0px;
    width: 42px;
    border-right:2px solid #dddddd;
}

/* 应该已经没用了，但是不知道当时加这个空格是什么目的，只知道目前会导致出现没有序号的假空行
#code-node .codeLine:after {
    content: " ";
    visibility: hidden;
}*/
```

> 💡 如果需要代码块的文本样式，将内容写在 `#code-node` 里，如下例👇
>
> ```css
> #code-node {
>     font-family: "宋体";
>     font-size:1.25em;
> }
> ```

## 引用块（Blockquote）修改版

> **微调 Blockquote 样式**（灰色条条、灰色字体）

![image-20210415010320133](img/image-20210415010320133.png)

> 💡如果不明白代码的结构，从
> library（https://hannesfrank.github.io/remnote-library/\#/library）里先引入原版的
> Blockquote 再用下面的 `Code` 和 `Customization` 进行替换

Code：

``` css
/* Style taken from Cato Minor: https://medium.com/better-programming/roamext-roam-extended-a-little-piece-of-code-with-mighty-power-a18184c0c5be */
[data-rem-container-tags~="blockquote"] > div:first-child .rem-text > div {
    font-size:0.9em; /* 字号小一点 */
	line-height:1.25em;/* 行高 1.25 */
    background-color: var(--quote-background-color, rgb(244, 242, 242));
    color:var(--quote-text-color, rgb(255, 204, 111));
    border-left: var(--quote-border-width) solid
    var(--quote-border-color, rgb(255, 204, 111));
    padding: 3px 11px;  
}

[data-rem-container-tags~="blockquotetree"] {
    font-size:0.9em; /* 字号小一点 */
    background-color: var(--quote-background-color, rgb(244, 242, 242));
    color:var(--quote-text-color, rgb(255, 204, 111));
    border-left: var(--quote-border-width) solid
    var(--quote-border-color, rgb(255, 204, 111));
    margin-left: calc(-6px - var(--quote-border-width));
    padding: 3px 6px;
}

/* Reset background on selection. */
.selected-rem [data-rem-container-tags~="blockquotetree"],
.selected-rem
    [data-rem-container-tags~="blockquote"]
    > div:first-child
.rem-text
    > div,
[data-rem-container-tags~="blockquotetree"].selected-rem,
[data-rem-container-tags~="blockquote"].selected-rem
    > div:first-child
.rem-text
    > div {
/* The default selection color is #cce2ff. I altered it slightly to have blockquotes still visible on selection. */
background-color: #dce2ff;
}
```

Customization：

``` css
:root {     
--quote-background-color: rgb(255, 255, 255);     
--quote-border-color: rgb(230, 230, 230);     
--quote-text-color: rgb(150, 150, 150);      
--quote-border-width: 5px; }
```

> 💡添加以下代码段，使标签收缩为一个圆点，移动到标签上时完整显示。
>
> ![image-20210516142919869](img/image-20210516142919869.png)  👉  ![image-20210516142935922](img/image-20210516142935922.png)

```css
/* 标签收缩到一个圆点 */
[data-rem-container-tags~="blockquotetree"] .hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete, [data-rem-container-tags~="blockquote"] .hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete {display: inline;}

[data-rem-container-tags~="blockquotetree"] .hierarchy-editor__tag-bar__tag, [data-rem-container-tags~="blockquote"] .hierarchy-editor__tag-bar__tag {    
   
	padding: 6px 3px; 		
	font-size: 0px;/* 隐藏tag文字 */          
               
}
[data-rem-container-tags~="blockquotetree"] .hierarchy-editor__tag-bar__tag:hover, [data-rem-container-tags~="blockquote"] .hierarchy-editor__tag-bar__tag:hover {font-size: 1em;}
```

> 💡添加以下代码段，隐藏 block-quote 的 bullet，修改 block-quote-tree 的 bullet 为灰色（鼠标聚焦时恢复显示）

```css
/* 隐藏 bullet */
[data-rem-container-tags~="blockquote"] .rem-bullet{
background:transparent;
}
[data-rem-container-tags~="blockquote"]:hover .rem-bullet{
background:#4b4b4b;
}

/* 灰色 bullet */
[data-rem-container-tags~="blockquotetree"] .rem-bullet{
background:#969696;
}
[data-rem-container-tags~="blockquotetree"]:hover .rem-bullet{
background:#4b4b4b;
}
```

> 💡如果用了 [Bigger LaTeX](https://github.com/hannesfrank/remnote-library/tree/master/public/scrolls/bigger-latex) 公式会偏大，以下是针对行内公式的修正：

```css
[data-rem-container-tags~="blockquote"] .katex-html {
    font-size: 1em;}
```



## 抬高 References 的位置

> 有朋友嫌 reference 离内容太远，因此有了这个 CSS

![img](img/F9RYX4Se_9_XMwZmhDZsvw)

CSS:

``` css
.rem-hierarchy-bottom {
    height:100px; 
}
```

## 动态彩虹字

> 参考CSS：https://blog.csdn.net/ChauncyWu/article/details/90211880
>
> 动态彩虹字应用场景不明，或许可以用作广告位招租？洗剪吹了解一下
> 💡一些需要**强提醒**的信息，用动态字可以很容易发现，或许是一种使用场景

![img](img/AmgrGEmkEYpwzQpD8EVsjw)

> 可以自定义速度、方向、颜色。

CSS：

``` css
[data-rem-container-tags~="rainbow"] > div:first-child .rem-text > div {    
    background-image: -webkit-linear-gradient(left, #147B96, #E6D205 25%, #147B96 50%, #E6D205 75%, #147B96);     
    -webkit-text-fill-color: transparent;     
    -webkit-background-clip: text;     
    -webkit-background-size: 200% 100%;     
    -webkit-animation:  maskedAnimation 1s infinite linear;     font-size: 18px; 
} 
@keyframes maskedAnimation {    
    0% {     
        background-position: 0 0;   
    }   
    100% {      
        background-position: -100% 0;   
    } 
}
```

## 牺牲一种高亮颜色，获得一个删除线样式

参考
[修改高亮颜色](#修改高亮颜色)，将文本高亮转换为字体颜色的方式，**为某种高亮颜色配置CSS样式为删除线**，这里以紫色
`purple` 为例

![img](img/eOEODMYx4Zh9mYDeLsyEJQ)

CSS：

``` css
 /* 牺牲一种高亮，获得一个删除线 */  
 .highlight-color--purple {     
     background-color: transparent!important;     
     color: #aaa;     
     text-decoration-line: line-through;     
 }
```

> ❗**因此引发的副作用：**（**💡已修正**）
>
> 1.  一个设定，全局所有生效，**所有应用了高亮的区域**都会转变为删除线的样式
> 2.  因为 background-color 被设为透明，悬浮栏中将无法正确显示颜色

👆修正效果：

![image-20210418194015876](img/image-20210418194015876.png)

修正 CSS：

```css
/* 文本悬浮窗加“A” */
body>div.rich-text-editor__selected-text-menu>div>span:nth-child(16)>span::before {
    content: "A";
}
/* ···悬浮窗加“A” */
.hierarchy-editor__rem-menutoolbar-buttons>span:nth-child(6)>span::before {
    content: "A";
}
```

> 这里没有给出 pdf 的修正部分，请参考 [修改高亮样式效果为改变文本颜色
> v3](#修改高亮样式效果为改变文本颜色-v3) 自行定义



## 下划线重定义（加大下划线和文字间的距离）

**需求背景**：默认的下划线距离与文字的距离近👇，中文紧贴下划线，英文穿过下划线。

![img](img/KpBtYd4CIpxJfk4nS6r-wA)

为了加大距离，我们将下划线样式重定义，得到如下效果👇

![img](img/SCDiYnTvok-H0CjLYDLTdA)

CSS：

``` css
.underline {    
    /* 隐藏默认下划线*/     
    text-decoration-line: none;
    
    /* 通过设置边框伪装成下划线 */  
    border-bottom: 2px solid red;       
    
    /* 下划线和文字的距离 */     
    padding-bottom: 1px;    
} 
```

具体属性定义自行查询。

> **💡提醒1**：因为**使用边框伪装为下划线**，所以如果**高亮**或者其他样式设置了**圆角**（border-radius），这个「下划线」就会弯起来，如下图的黄色高亮👇
>
> ![img](img/llV9JKIw8xyYvoY2HdHBkA)
>
> **💡提醒2**：下面这段CSS也能达到同样的目的，但是**不能和加粗兼容**（显示效果为加粗的文字不显示下划线，原因不明）
>
> ``` css
> .underline {
>     text-decoration: red solid underline;/* 只想增加文字和下划线的距离，不定制样式可删除本行 */
>     text-underline-position: under;     
> }
> ```



## 修正 LaTeX 公式中的下划线

在使用某些方式重定义下划线的实现后，在 LaTex 公式中如果使用了 `\underline{}` 会出现两种下划线（自定义样式+ LaTex 样式），这时就需要把自己定义的下划线取消。

> 这里就不放示例图了，如果你需要使用，自然是你已经出现这个问题了

对应 CSS 是： 

```css
span.mord.underline{
    
}
```

具体内容根据**使用的下划线实现**反向操作。（例如红色下划线就改成 白色/透明 之类的）

> **💡** 作为一个 quick-fix，不确定是否有效，目前未发现问题 。



## 加大链接的下划线和文字间的距离

根据上面（[下划线重定义](#下划线重定义加大下划线和文字间的距离)）的下划线样式修改方式，我们同样能对**链接**的下划线样式进行修改，这里以最简单的增大距离为例：

默认情况下的距离👇

![image-20210503111034302](img/image-20210503111034302.png)

修改后的距离👇

![image-20210503111256601](img/image-20210503111256601.png)

CSS：

```css
.LinkNode{
	text-underline-position: under;
}
```



## 在预览和引用 portal 中隐藏别名 alias

> 来源：<https://forum.remnote.io/t/declutter-aliases-show-them-only-when-needed/2854>

举例：一个带别名的 Rem👇

![img](img/D0nD2_v39C0Uqc1JcQaLbw)

默认情况下，将在预览和引用的 portal 中看到别名👇

![img](img/3yPHBNYg8IYdQLVN7rXeMg)

使用 CSS 隐藏别名后👇

![img](img/lZwA2BSiczthlfe9bBbu0w)

CSS:

``` css
/* Hide aliases unless parent of the alias is zoomed in */
.tree-node-container .tree-node-container [data-rem-container-tags~="aliases"] {
   display : none;
}  

/* Hide aliases also inside full hover preview of references */
#document-hover-preview__popup .tree-node-container [data-rem-container-tags~="aliases"] {
display: none;
}
```

## 侧边批注（通过打 Tag 实现）

> 从论坛 https://forum.remnote.io/t/sidenotes-or-marginnotes/1371
> 中找到的进行样式修改

打 Tag 前👇

![image-20210524085957076](img/image-20210524085957076.png)

通过打 Tag 进行侧边批注👇（**sidenoteleft**
、**sidenoteright**）

![image-20210524090806128](img/image-20210524090806128.png)

![sidenote](img/sidenote.gif)

> ❗❗ 为了保证显示效果，请尽量将批注 Rem 放到被批注 Rem 的**上同级**

CSS：

``` css
[data-rem-container-tags~="sidenoteleft"] {
    font-size:0.75em;/* 字体大小 */
    color:#555;/* 文字颜色 */
    width: 45%;/* 批注窗口宽度 */
    /*👆1.5版本修改为25% */
	
    /* 相对上级元素位置 */
    left: -55%;
    /*👆1.5版本修改为1% */
    position: absolute;
}

[data-rem-container-tags~="sidenoteright"] {
    font-size:0.75em;/* 字体大小 */
    color:#555;/* 文字颜色 */
    width: 45%;/* 批注窗口宽度 */
    /*👆1.5版本修改为25% */
	
    /* 相对上级元素位置 */
    right: -50%;
    /*👆1.5版本修改为1% */
    position: absolute;
}

[data-rem-container-tags~="sidenoteleft"],
[data-rem-container-tags~="sidenoteright"]
{
    /* 批注窗口样式 */
    border-top:2px dotted #ddd;
    border-bottom:2px dotted #ddd;
    padding:10px 5px 15px 20px;
    background: #fbfbfb;
    border-radius:10px;
}
/* 鼠标聚焦时 */
[data-rem-container-tags~="sidenoteleft"]:hover,
[data-rem-container-tags~="sidenoteright"]:hover
{
  z-index:999;/* 堆叠优先级 */
  color:black;/* 恢复黑字 */
}

/* 标签收缩到一个圆点 */
[data-rem-container-tags~="sidenoteleft"] .hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete,
[data-rem-container-tags~="sidenoteright"] .hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete
{
	display: inline;
}

[data-rem-container-tags~="sidenoteleft"] .hierarchy-editor__tag-bar__tag,

[data-rem-container-tags~="sidenoteright"] .hierarchy-editor__tag-bar__tag
{    
	padding: 6px 3px; 
    /* 👆 1.5版本删除该行 */
	font-size: 0px;/* 隐藏tag文字 */          
           
}
	
[data-rem-container-tags~="sidenoteleft"] .hierarchy-editor__tag-bar__tag:hover,
[data-rem-container-tags~="sidenoteright"] .hierarchy-editor__tag-bar__tag:hover
{
	font-size: 1em;
    /* 👆 1.5版本删除该行 */
} 
```

延长线：

```css
/* 鼠标聚焦时显示延长线*/
[data-rem-container-tags~="sidenoteleft"]:hover::after{
	right: -700px;
	top: -25px;

    position: absolute;
	content: "-----------------------------------------------------------";
    font-size: 30px;
    color:#eaeaea;
}
[data-rem-container-tags~="sidenoteright"]:hover::after{
	left:  -700px;
	top: -25px;

    position: absolute;
	content: "----------------------------------------------------------";
    font-size: 30px;
    color:#eaeaea;
}
```

计数模块：

```css
/* 计数重置 */
body {
    counter-reset: sidenote-counter;
}

/* 序号样式 */
[data-rem-container-tags~="sidenoteleft"]:before
{
	border:2px dotted #ddd;
    padding:3px 3px 3px 3px;
    background: #fbfbfb;
    border-radius:0px;

	right: 2px;
	top: -26px;

    position: absolute;
	content: counter(sidenote-counter);
    font-size: 1em;
    color:#555;
}
[data-rem-container-tags~="sidenoteright"]:before
{
	border:2px dotted #ddd;
    padding:3px 3px 3px 3px;
    background: #fbfbfb;
    border-radius:0px;

	left: 2px;
	top: -26px;

    position: absolute;
	content: counter(sidenote-counter);
    font-size: 1em;
    color:#555;
}

/* 计数 */
[data-rem-container-tags~="sidenoteleft"],
[data-rem-container-tags~="sidenoteright"]
{
	counter-increment:sidenote-counter;
	
}
```

## Pop 批注（通过打 Tag 实现）

> 建议使用 [第 2 版](#Pop-批注-V2)

作为侧边批注的补充形式，优势是内容默认不显示，占用位置小。

![popnote](img/popnote.gif)

CSS：

> ❗❗ 对于使用全宽（Full Width）的用户，把宽度改成这个👇，不然会闪（宽度不足）
>
> ```css
> width:calc(90vw); /* 90%宽度，根据实际情况微调 */
> ```

```css
[data-rem-container-tags~="popnote"] {
    /* 挤出窗口 */
	width:800px; /* 👈 Full-Width 需修改*/
    right:-5000px;
    position: absolute;

    /* 窗口样式 */
    border:2px dotted #ddd;
    background: #fbfbfb;
    border-radius:10px;
}

/* 位置修正 */
[data-rem-container-tags~="popnote"]:hover
{
	margin:auto;
	left:0;
	right:0;

    z-index:999;/* 优先级top */
}
[data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar
{
	left:-5000px;
}
[data-rem-container-tags~="popnote"]:hover
 .hierarchy-editor__tag-bar
{
	left:0px;
}

/* 标签样式 */
[data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar__tag
{
	color:#FFE894;
	background:#FFE894;
}
[data-rem-container-tags~="popnote"]:hover .hierarchy-editor__tag-bar__tag
{
	color:#F1F1F1;
	background:#F1F1F1;
}

[data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar__tag:before
{
	content:"📑";
	font-size:16px;
}
[data-rem-container-tags~="popnote"]:hover
 .hierarchy-editor__tag-bar__tag:before
{
	content:"";
}


/* 隐藏标签名 */
[data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar__tag .RichTextViewer
{
	display:none;
}
[data-rem-container-tags~="popnote"]:hover .hierarchy-editor__tag-bar__tag .RichTextViewer
{
	display:inline;
	color:black;
}
[data-rem-container-tags~="popnote"]:hover .hierarchy-editor__tag-bar__tag
{
	display:inline;
	color:black;
}

/* 隐藏标签的X */
[data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete {display: none;}
[data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar__tag:hover .hierarchy-editor__tag-bar__tag__delete {display: inline;}
```

> 💡鼠标聚焦时，插回它本来在文档中所处的位置：
>
> ```css
> [data-rem-container-tags~="popnote"]:hover {position: relative;}
> ```



## Pop 批注 V2

> 根据 [论坛](https://forum.remnote.io/t/sidenotes-or-marginnotes/1371) 里的 CSS 做的修改版，使用逻辑与第一版一致，同时不存在第一版里一些未能解决的问题，且代码量更少

CSS：

```css
[data-rem-container-tags~=popnote] {
  position: absolute;
  right:-20px;
  border:2px dotted #ddd;
  background: #fbfbfb;
  border-radius:10px;
  z-index: 99;  
}

[data-rem-container-tags~=popnote]:not(:hover):not(:focus-within)::before {
  content: "📑";
  background: #FFE894;
}

[data-rem-container-tags~=popnote]:not(:hover):not(:focus-within) > div {
  display: none;
}

[data-rem-container-tags~=popnote]:hover,
[data-rem-container-tags~=popnote]:focus-within {
  display: inline-block;
  width: 800px;
}
```

> 💡**1.5版本**修复了`data-rem-container-tags`，但是 CSS 的位置关系发生了变化，目前暂时采用以下代码段
>
> ```css
> [data-rem-container-tags~=popnote] {
>   position: absolute;
>   right:10%;/* 1.4的时候是 -20px的 */
>   border:2px dotted #ddd;
>   background: #fbfbfb;
>   border-radius:10px;
>   z-index: 99;  
> }
> 
> [data-rem-container-tags~=popnote]:not(:hover):not(:focus-within)::before {
>   content: "📑";
>   background: #FFE894;
> }
> 
> [data-rem-container-tags~=popnote]:not(:hover):not(:focus-within) > div {
>   display: none;
> }
> 
> [data-rem-container-tags~=popnote]:hover,
> [data-rem-container-tags~=popnote]:focus-within {
>   display: inline-block;
>   width: 800px;
> }
> 
> [data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar__tag .hierarchy-editor__tag-bar__tag__delete
> {
> 	display: inline;
> }
> [data-rem-container-tags~="popnote"] .hierarchy-editor__tag-bar__tag
> {font-size: 0px;/* 隐藏tag文字 */}
> ```
>
> 

## 修改引用 Rem Reference 样式（竖线及文本）

默认样式：![image-20210418190815694](img/image-20210418190815694.png)

修改后样式：![image-20210418190855553](img/image-20210418190855553.png)

> **💡**具体样式请自定义，给出的代码块只作为示例

示例 CSS：

``` css
/* Reference前的“|” */
.rem-indented-indicator {    
    color:green;
    /* display:none;*/ 👈去掉注释，隐藏竖线
}
/* Reference文本*/
.rem-reference {
	color:red;
	border:2px solid #ddd;
}
```

💡只需要隐藏**引用（Rem Reference ）**前的竖线，使用这段 CSS 即可：

```css
.rem-indented-indicator {    
    display:none;
}
```

## 在引用 Rem Reference 前后添加方括号

样式效果：![image-20210510193812218](img/image-20210510193812218.png)

在其他一些双链软件中，通常将引用 Reference 以方括号包裹。RemNote 的方案是在前方加入一个 `|`，如果不习惯这种样式，希望得到与其他软件保持一致的视觉效果，可使用以下 CSS 代码段得到图示效果。

```css
/* 隐藏Reference前的“|” */
.rem-indented-indicator {    
    display:none;
}

/* Reference文本 前 */
.rem-reference:before {
	content:"[[";
	color:#ddd;
}
/* Reference文本 后 */
.rem-reference:after {
	content:"]]";
	color:#ddd;
}
```



## 隐藏引用 Rem Reference 的父级 Rem 名

**需求背景**：在进行使用引用（Rem Reference）时，可能在一些情况下会出现父级 Rem 名（即存在一个包含父级 Rem 名的路径）

默认显示：![image-20210505035021738](img/image-20210505035021738.png) 

隐藏后：![image-20210505035637806](img/image-20210505035637806.png)

这一情形的触发条件可能是**父级 Rem 的名称长度小于等于2**、**存在引用的循环嵌套**或是其他未知情形，总之如果需要隐藏这些内容，则可以采用以下 CSS：

```css
/* 隐藏Reference前的“|” */
.rem-indented-indicator {    
    display:none;
}

/* 隐藏父级Rem名 */
.rem-reference.button.rem-reference-link .gray {    
    display : none; 
}
/* 隐藏间隔的“>” */
.rem-reference.button.rem-reference-link .join-arrow {    
    display : none; 
}
```



## 修改多窗口模式的窗口样式（节约窗口空间）

**使用前提**：

1. 版本要求，更新 Version 1.3.8 后
2. 功能开启，`Settings` → `Labs` → `Windowed Panes`

**默认官方样式**，窗口空间占用较大👇

![image-20210505003231783](img/image-20210505003231783.png)

**应用 CSS 后**，节约了一些窗口空间，鼠标移动到右上角时，显示窗口功能按钮👇

![image-20210505003508852](img/image-20210505003508852.png)

CSS：

```css
.mosaic-tile .mosaic-window-toolbar .mosaic-window-controls.bp3-button-group > button {
  padding: 2px;
  background: #fff;
  border: 0;
  cursor: pointer;
}
.mosaic-tile .mosaic-window-toolbar {
  position: absolute;
  right: 8px;
  top: 4px;
  box-shadow: 0 0 10px -3px rgb(0 0 0 / 55%), 0 0 1px 0px rgb(0 0 0 / 55%) !important;
  opacity: 0;
  width: 50px;
}
.mosaic-tile .mosaic-window-toolbar:hover {
  opacity: 1;
  width: unset;
}
.mosaic-tile .mosaic-window-toolbar .mosaic-window-title {
  display: flex;
  align-items: center;
  justify-content: center;
  padding-left: 8px;
}
.mosaic-tile .mosaic-window-toolbar .mosaic-window-title::before {
  content: "\f0b2";
  display: inline-block;
  opacity: 1;
  margin: 0 0.25rem 0 0;
  width: 1.18em;
  height: 1em;
  font-family: Icons;
  font-style: normal;
  font-weight: 400;
  text-decoration: inherit;
  text-align: center;
  font-size: 1em;/* version 1.4 之后好像要大概 1.4em 更合适*/
  color: rgb(116, 120, 120);
}
```

> 💡建议配合 [缩小滚动条样式](#修改滚动条样式缩小宽度) 使用



> 1.5版本，应对移动图标消失问题，最后一块代码修改为如下代码段
>
> ```css
> .mosaic-tile .mosaic-window-toolbar::before {
>   content: "\f0b2";
>   display: inline-block;
>   opacity: 1;
>   margin: 0.25rem 0.35rem 0rem 0.5rem;
>   width: 1.25em;
>   height: 1em;
>   font-family: Icons;
>   font-style: normal;
>   font-weight: 400;
>   text-decoration: inherit;
>   text-align: center;
>   font-size: 1.2em;
>   color: rgb(116, 120, 120);
> }
> ```
>
> 也可以选择拉大两个图标的距离，留空间给鼠标拖动👇
>
> ![image-20211211093545878](img/image-20211211093545878.png)
>
> ```css
> .mosaic-window-toolbar .gap-2 {    gap: 1.5rem; }
> ```
>
> 

## 应对多窗口和小窗口下 Rem 前的 ··· 无法完整显示的问题

![image-20210613095654365](img/image-20210613095654365.png)

```css
#document {
		padding-left: 25px;
		width: calc(100% - 70px);
	}
```

## 修改当前聚焦的 Rem 的显示样式（添加醒目边框）

这里一共提供**直角、圆角、直角阴影、圆角阴影** 4 个 CSS，有细微差别，自行选择

![image-20210619224634656](img/image-20210619224634656.png)



直角：

```css
#hierarchy-editor .rem-container--focused .rem-text{
    outline: 2px solid #72A2D8;
}
```



圆角：

```css
#hierarchy-editor .rem-container--focused .rem-text{
	border-radius: 3px;
	/* x偏移量 | y偏移量 | 阴影模糊半径 | 阴影扩散半径 | 阴影颜色 */
    box-shadow: 0px 0px 0px 2px #72A2D8;
}
```



直角阴影：

```css
#hierarchy-editor .rem-container--focused .rem-text{
    outline: 2px solid #72A2D8;
    /* x偏移量 | y偏移量 | 阴影模糊半径 | 阴影颜色 */
    box-shadow: 4px 4px 4px #72A2D8;
}
```



圆角阴影：

```css
#hierarchy-editor .rem-container--focused .rem-text{
	border:2px solid #72A2D8;
	border-radius: 3px;
	/* x偏移量 | y偏移量 | 阴影模糊半径 | 阴影颜色 */
    box-shadow: 4px 4px 4px #72A2D8;
}
```

## 修改当前聚焦的 Rem 的显示样式（高亮前面的线）

> 从某个主题精简过来的，原本间隔的线颜色好像会变化，被我砍了

![image-20210918011423890](img/image-20210918011423890.png)



CSS:

```css
#hierarchy-editor .TreeNode:hover {
    border-color: #72A2D8 !important;
}
#hierarchy-editor .TreeNode:focus-within {
    border-color: #72A2D8 !important;
    border-width: 2px;
}
```





## 修改复选框（checkbox）为圆形

![image-20210620160131927](img/image-20210620160131927.png)

CSS:

```css
.rem-checkbox {
  width: 18px;
  height: 18px;
  background-color: #ffffff;
  border: solid 1px #dddddd;
  -webkit-border-radius: 50%;
  border-radius: 50%;
  font-size: 0.8em;
  margin: 0 10px 0 0; /* 第一个参数为高度*/
  padding: 0;
  position: relative;
  display: inline-block;
  vertical-align: top;
  cursor: default;
  -webkit-appearance: none;
  -webkit-user-select: none;
  user-select: none;
  -webkit-transition: background-color ease 0.1s;
  transition: background-color ease 0.1s;
  outline: none;
}

/* 打勾后的背景色 */
.rem-checkbox:checked {
  background: #0075ff;
}

.rem-checkbox:checked:after {
  content: "";
  top: 4px;
  left: 3px;
  position: absolute;
  border: #fff solid 2px;
  border-top: none;
  border-right: none;
  height: 4px;
  width: 8px;
  -moz-transform: rotate(-45deg);
  -ms-transform: rotate(-45deg);
  -webkit-transform: rotate(-45deg);
  transform: rotate(-45deg);
}
```

> 💡如果调整过字体的大小行高等参数，可能会影响复选框的位置高度，可以通过 `margin` 的第一个参数进行修改，以下为额外配置示例

```css
/* 普通文本 */
.rem-checkbox {
  margin: 7px 10px 0 0;
}

/* 顶部标题 */
.document-title .rem-checkbox {
  margin: 9px 10px 0 0 !important; /* 经测试，h1/h2/h3 的优先级应该是比顶部标题高 */
}

/* h1 */
.rem-header--1 .rem-checkbox {
  margin: 15px 10px 0 0;
}

/* h2 */
.rem-header--2 .rem-checkbox {
  margin: 11px 10px 0 0;
}

/* h3 */
.rem-header--3 .rem-checkbox {
  margin: 7px 10px 0 0;
}

```



# CSS 主题

> 目前 RemNote 主题较少，存在 Bug、兼容性问题，且不便于通过 Wiki
> 分享（代码量太大），通过链接+图片方式分享即可，下面给出一个例子🌰

## Light Blue Theme（示例）

[https://github.com/ethomasv/RemNoteTheme](https://github.com/ethomasv/RemNoteTheme)
（示例，有 Bug）

![image-20210418013632600](img/image-20210418013632600.png)

## RemNote Light Theme

[https://www.remnote.io/a/remnote-light-theme/6016e913ac98ad0034aefcb9](https://www.remnote.io/a/remnote-light-theme/6016e913ac98ad0034aefcb9)

![](img/_nHn-qFPS6W5k8JuiZ0Rp05tL0cWTelKMLI5snslZxyaDLymZMGqZyaaFvTHejif3v_qUo1Fw7VPvgVTeoGOd0rAlj8R2cLfHjRoeO2thCTDJUw4Zks2H4JkVNXV0Ibt.png)

![](img/4qQow8Xw9ImQ2Eiz95wcwn_24KhmhP2h7j9VVVespQeJrQN_MeBvdJS6cT6Xviq1TF7VKX1O0i8S2SW4KR9AexwBTIDS4unEHtVr-_Co41C0qu1ee4FZy7DcI_FVtOdv.png)

![](img/8DgDKF47yK_qyec0ZcntIRkcj7at0796tVegNvixFgC2A2wgBf6r-fPZC8xK2z77mPgT54iDfGJmjf-f299_yjfh1IAnUW-h9oYy5nmx-zaKI7K86K_x6Zz05hRLR6g0.png)

## RemNote Dark Theme

[https://github.com/eustachi0/RemNoteThemes](https://github.com/eustachi0/RemNoteThemes)

> ❗卡顿警告❗ 总长 4500 行
>
> 💡进入 md，点击代码块右上角复制按钮，复制后（显示copied✅）在 `Custom CSS` 中粘贴即可

![image-20210620171012393](img/image-20210620171012393.png)

![DarkThemeVer1.0-Optionals](https://forum.remnote.io/uploads/default/original/2X/2/27b62806cc9fff6109fd4c5d25af62a97e95a1bb.gif)

![DarkThemeVer1.0-Preview1](https://forum.remnote.io/uploads/default/original/2X/a/afaae9480c011157171c51ec0ac16f7ef3fdba67.gif)

