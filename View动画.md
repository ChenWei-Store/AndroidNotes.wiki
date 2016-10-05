简介
------------------------------------------
View动画是作用于View上的渐变动画，它只支持平移，缩放，旋转和透明几种动画。你可以在一个view上执行1种动画，也可以组合动画  

View动画的核心类在android.view.animation包中，几个主要的类是AlphaAnimation, RotateAnimation, ScaleAnimation, TranslateAnimation，AnimationSet（注意不是AnimatorSet）   

View动画经常在资源文件中定义，资源文件目录为res/anim/filename.xml
详细内容见[view Animation Resource](https://developer.android.com/guide/topics/resources/animation-resource.html#View)

view动画与属性动画区别
-----------------------------------------------

 1. View动画只能作用于View或者view子类，非View相关类你需要继承View重写一个新的类才可以使用View动画   
    属性动画可以作用于任何Object实例，只要该Object实例拥有该属性成员变量       
 2. View动画只支持平移，缩放，旋转，透明动画    
    属性动画支持Object实例中所有已有属性的动画化   
 3. View动画只改变了View在屏幕上绘制的位置，并没有改变view自己的属性，因此对一个进行过平移动画的view执行点击操作
    并不会响应事件，只有点击未动画前的位置才会响应事件    
    而属性动画除了重新在界面上绘制外，还保存了最新的属性值   
 4. View动画代码简单，如果你使用View动画就可以实现你的需求的话，就优先使用View动画   
