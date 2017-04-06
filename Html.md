### 关于margin的两个特殊的知识点需要特别的留意：
 
**第一个问题：**

两个盒子垂直显示的时候，如果上方的盒子设置了margin-bottom: Mpx并且下方的盒子设置了 margin-top:Npx；那么两者的实际间距并不是M+N而是M、N两者的最大值。

**第二个问题：**

两个盒子嵌套显示的时候，想通过给内部的盒子设置margin-top:Mpx;使其距离外部盒子顶部产生一定距离；此时发现无效，需要给外部盒子设置overflow: hidden;方可解决该问题


## 浮动(float)的作用

1. 利用浮动(float)实现图文环绕
2. 浮动(float)制作导航栏
3. 浮动(float)实现网页布局

## 定位(position)的语法

position:relative | absolute | static | fixed ; 
top | right | bottom | left：Mpx ;

* 一般而言，定位(position)会与top、right、bottom、left属性联合使用
* 定位(position)有四种类型：static、absolute、relative、fixed
* 一般会为top、right、bottom、left属性设置具体的值，比如15px

### 第一种定位(position)：static

position:static是CSS中默认的定位类型，在该类型下元素以标准流的显示方式，其位置不受top、bottom、left、right的影响。

### 第二种定位(position)：absolute

* 当为一个单独的元素设置position:absolute，那么该元素会以浏览器左上角(<body></body>左上角)为基准设置定位。
* 当元素发生嵌套时，如果父元素没有设置定位或者position为static；此时，给子元素设置position:absolute；在该情况下：子元素的定位以浏览器左上角(<body></body>左上角)为基准。
* 当元素发生嵌套时，如果父元素没有设置定位(position为static除外)；此时，给子元素设置position:absolute；在该情况下：子元素的定位以父元素的左上角为基准。
* 当为元素设置了position:absolute，那么该元素会脱离标准流(脱标)，这一点和浮动很像。
* 为行内元素比如<span></span>设置position:absolute后该行内元素转化为了行内块元素

### 第三种定位(position)：relative

* 元素设置position:relative后会根据top、right、bottom、left的值并以其原始位置为参照进行移动
* 元素设置position:relative后该元素不会脱离标准流
* 元素设置position:relative后不能进行元素的模式转换，比如：不能将行内元素<span></span>转换为行内块元素
* position:relative一种常见的用法：子绝父相，即子元素设置绝对定位position:absolute而父元素设置相对定位position:relative

### 第四种定位(position)：fixed

图片一直固定在某个位置，当我们拖动滚动条时它的仍然保持不变
在此，小结position:fixed的特点

* 为元素设置position:fixed后该元素会固定定位且不占位置，脱离了标准流
* 可利用position:fixed将行内元素转化为行内块元素
* 在设置position:fixed后可通过z-index进行层次分级

## 元素的居中显示

在此分两种情况讨论

* 元素在标准流中的居中显示
* 使用了position属性的元素居中显示

### 元素在标准流中的居中显示

在标准流中元素居中采用的是：
`margin: 0 auto;`

### 使用了position的元素居中显示

* 在该示例中两个<div></div>发生了嵌套，它们分别使用了类选择器firstBox和secondBox
* firstBox中设置margin: 0 auto;实现外层<div></div>的居中显示
* secondBox设置了position: absolute，所以内部<div></div>会脱离标准流。为了使得内部<div></div>能相对于外部<div></div>移动，所以在firstBox设置position: relative;
* 在secondBox中设置left: 50%和margin-left: -205px;使得内部<div></div>居中显示。其中，left: 50%表示内部元素向右移动父元素的一半距离；margin-left: -205px;表示内部元素再向左移动自身的宽度的一半
* 观察firstBox和secondBox关于position属性的设置，外部父元素使用了position: relative，内部子元素使用了position: absolute，即子绝父相

### 规避脱标流

有时候会使用float和position来实现某种效果，但是很可能导致某些元素脱离标准流(脱标)；所以，应尽可能地避免脱标

* 网页布局过程中尽量使用标准流布局
* 标准流不能解决的问题优先考虑使用浮动
* 浮动不能解决的问题再考虑使用定位
* 在子元素中使用margin-left:auto 将其置于父元素的最右边
* 在子元素中使用margin-right:auto将其置于父元素的最左边
* 在子元素中使用margin 0 auto;使其在父元素内水平居中显示

