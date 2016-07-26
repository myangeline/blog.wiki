# 1px边框问题
在移动设备上会出现一像素边框的问题，最小的一个像素，但是在一些高清屏上显示出来明显比较宽，其实这个问题，就是因为高清屏的
分辨率高，使用了更多的物理像素来表示一个像素，这个还是很蛋疼的...反正呢就是在高清屏中（retina）1dpr！= 1px的

要实现1px的方法也很多的，不过感觉都是比较麻烦

## 1. viewport+rem
听说这个方案还是比较好的

在 `devicePixelRatio = 2` 时，输出 `viewport`:

    <meta name="viewport" content="initial-scale=0.5, maximum-scale=0.5, minimum-scale=0.5, user-scalable=no">

在 `devicePixelRatio = 3` 时，输出 `viewport`:

    <meta name="viewport" content="initial-scale=0.3333333333333333, 
    maximum-scale=0.3333333333333333, minimum-scale=0.3333333333333333, user-scalable=no">
同时通过设置对应`viewport`的`rem`基准值，这种方式就可以像以前一样轻松愉快的写`1px`了

## 2. transform:scale(0.5)
实现方式：

    {
        height:1px;
        -webkit-transform: scaleY(0.5);
        -webkit-transform-origin:0 0;
        overflow: hidden;
    }

这个方式可以在不影响全局的元素的倍率的情况下实现`1px`，但是，他没法实现圆角，而且代码比较多呀...
而且只能单独使用，如果嵌套了，`scale`也会对包含的元素产生影响。所以一般这个方案是配合 `:after` 和 `:before`伪类使用。
这个方法最多可以画四条边框，不能实现圆角(有人说可以实现，不知道怎么实现的...)：子元素画两条，父元素画两条

    .div1{
        position: relative;
    }
    .div1:after{
        content: '';
        transform: scaleY(0.5);
        transform-origin:0 0;
        border-top: 1px solid red;
        position: absolute;
        width: 100%;
        display: block;
        left: 0;
        bottom: 0;
    }

## 3. box-shadow
利用css 对阴影处理的方式实现0.5px的效果

    .div2{
        box-shadow:0 1px 1px -1px rgba(0, 0, 0, 0.5);
    }
**优点**: 基本所有场景都能满足，包含圆角的button，单条，多条线

**缺点**: 颜色不好处理，没办法看那个只颜色，只能目测了， 黑色 `rgba(0,0,0,1)` 最浓的情况了。有阴影出现，不好用。

## 4. background-image
设置 `1px` 通过 `css` 实现的 `image`，`50%` 有颜色，`50%` 透明

    .border {
        background-image:linear-gradient(180deg, red, red 50%, transparent 50%),
        linear-gradient(270deg, red, red 50%, transparent 50%),
        linear-gradient(0deg, red, red 50%, transparent 50%),
        linear-gradient(90deg, red, red 50%, transparent 50%);
        background-size: 100% 1px,1px 100% ,100% 1px, 1px 100%;
        background-repeat: no-repeat;
        background-position: top, right top,  bottom, left top;
        padding: 10px;
    }
**优点**: 配合`background-image`, `background-size`, `background-position` 可以实现单条，多条边框。边框的颜色随意设置

**缺点**: 如果有圆角的效果 圆角的地方没有线框的颜色。都要写的代码也不少

## 5. 用图片
直接上代码：

    .border-image{
        border-image:url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAAECAYAAABP2FU6AAAAGXRFWHR
            Tb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAB5JREFUeNpiPnH8zH/G////MzAxAAHTyRNn/wMEGABpvQm9g9TJ1Q
            AAAABJRU5ErkJggg==") 2 0 stretch;
        border-width: 0px 0px 1px;
    }

**优点**: 没有什么特别的优点，只能说简单！

**缺点**: 也可以通过修改图片来达到圆角的效果，但是由于图片的原因，压缩过后的图片边缘变模糊了（不放大的情况下不明显），
需要引用图片或者`base64`，边框颜色修改起来不方便。

## 6. 总结
总的来说，应该是 `transform` 配合伪类元素使用的方法比较好用，当然这是相对独立的元素来说的，
比如只需要一条分隔线的情况，这样简单易用...要是大面积使用的话还是使用 `viewport`，这个方法应该是最完美的了