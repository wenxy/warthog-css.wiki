概述
你不需要懂css，只要你能看懂UI设计稿件，就能布局CSS

使用范围
目前建议在页面元素较少的场景使用，适合于mobile开发
gitHub
 
引入css，js
<!--布局相关的css，以f-ly开头的样式-->	
<link rel="stylesheet" href="http://192.168.1.10:10000/demo/css/layout.min.css">
<!--美化样式，入字体，颜色设置等等-->
	<link rel="stylesheet" href="http://192.168.1.10:10000/demo/css/beatufy.min.css">
    <script src="http://192.168.1.10:10000/demo/js/jquery-1.11.3.min.js"></script>
    <script src="http://192.168.1.10:10000/demo/js/layout.min.js"></script>
如何使用框架快速实现UI设计？
1、每个布局块，都是一个div
<div class="f-ly-relative">
   
</div>
2、在布局块f-ly-relative写子元素，设置子元素的属性
     属性有
     v=left|center|right            用来设置垂直方向的排列，此属性设置后，top，bottom失效
     h=top|middle|bottom       用来设置水平方向的排列，此属性设置后，right ，left 失效
     top=数字                          离div块顶部距离，单位px
     left=数字                          离div左边框距离，单位px
     right=数字                        离div右边框距离，单位px
     bottom=数字                    离div底顶部距离，单位px
     col=数字                         表示子元素在此div属于第几列

   left，top，right，bottom都是相对于f_ly_relative边框的距离；
看懂UI设计稿
warthog在线文档 > 游易HTML编写框架 > image2015-11-6 13:43:54.png

分析ui稿：
1、分4个div块
<div class="f-ly-relative">
    
</div>
<div class="f-ly-relative">
    
</div>
<div class="f-ly-relative">
    
</div>
<div class="f-ly-relative">
    
</div>
2、第一个div只需要 “我的推广” 文字，并且距离顶部14px，距离左边16px，OK，那么top=14，left=16，col=1
<div class="f-ly-relative">
     <span class="f-ft-size-14 f-ft-color-35"  col="1" top="14" left="16">我要推广：</span>
</div>
<div class="f-ly-relative">
    
</div>
<div class="f-ly-relative">
    
</div>
<div class="f-ly-relative">
    
</div>
3、第二个div，比较复杂，包含了4个内容；
   内容拆分成，图片img，标题span，链接a，按钮span
   图片：col="1" top="14" left="16"
   标题： col="2" top="14" left="72"
   链接： col="2" bottom="14" top="35" left="72" right="72"  
   按钮： col="3" right="16" v="middle" right="16"  --用到垂直居中v属性
<div class="f-ly-relative">
    <span class="f-ft-size-14 f-ft-color-35"   col="1" top="14" left="16">我要推广：</span>
</div>
<div class="f-ly-relative"  >
    <img class="f-ly-avatar-40" col="1" top="14" left="16" src="../images/avatar.jpg" />
    <span class="f-ft-size-14 f-ft-color-e05012" col="2" top="14" left="72">刀塔传奇</span>
    <div class="f-ly-prom" col="2" bottom="14" top="35" left="72" right="72"   >
        <a class="f-ft-size-12" href="http://www.youyi123.cn/user/inviteReg.html?inviter=91562" >
            http://www.youyi123.cn/user/inviteReg.html?inviter=91562
        </a>
    </div>
    <span class="f-ly-tg-btn f-ft-size-12 f-ft-color-e05012" col="3"  right="16" v="middle" right="16">分享</span>
</div>
4、其他2个div块都一样，，复制就搞定啦
里面使用了通用的字体，按钮样式，链接样式，你也可以自定义样式；


下一版本计划：
1、子元素的相对距离，不依赖div块外边框，而是依赖各自附近的子元素。

2.0.0版本新增
1、f-ly-relative布局，增加相对子元素布局；
2、增加列布局；

相对子元素布局新增功能使用手册
     top=数字|字符                          离div块顶部距离，单位px
     left=数字|字符                          离div左边框距离，单位px
     right=数字|字符                        离div右边框距离，单位px
     bottom=数字|字符                    离div底顶部距离，单位px

例子是最好的手册

warthog在线文档 > 游易HTML编写框架 > image2015-11-11 16:57:28.png
实现，b元素相对a元素左边距为20，那么为b元素添加  left="a>20" 即可；(更新图片id>rid，避免与id属性重复)
rid同一个页面中必须唯一；
 
<div class="f-ly-relative"> 
 <div rid="a" left="12">我是A元素</div>
 <div  left="a>20">我是B元素</div>
</div>
增加列布局手册
使用f-ly-column样式，为子元素增加col属性，col指定列的宽度，值带px单位，则固定为设置的值宽，如果没有px单位，则占窗体的百分比宽
<div class="f-ly-column">
    <div col="33" class="f-ly-inlne f-ly-txt-center">我是第一列，我占窗体宽度的33%</div>
    <div col="180px" class="f-ly-inlne f-ly-txt-center">我是第二列，我的宽度是180px</div>
</div>
效果(为了体现效果，我给div家了边框)：
warthog在线文档 > 游易HTML编写框架 > image2015-11-12 11:39:45.png


备注：relative布局，目前未解决图片延时加载导致的宽高计算为0的问题，因此2.0.1版本之前，请在有图片的relative布局，使用div套住图片，并给div设置固定宽高。

