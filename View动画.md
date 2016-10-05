简介
------------------------------------------
View动画是作用于View上的渐变动画，它只支持平移，缩放，旋转和透明几种动画。你可以在一个view上执行1种动画，也可以组合动画  

View动画的核心类在android.view.animation包中，几个主要的类是AlphaAnimation, RotateAnimation, ScaleAnimation, TranslateAnimation，AnimationSet（注意不是AnimatorSet）   

View动画经常在资源文件中定义，资源文件目录为res/anim/filename.xml  
View动画有一个属性为android:startOffset，这个属性可以指定某个动画开始的时间，我们可以通过这个属性来实现动画的顺序播放。

除此之外，还有三组属性比较重要：
android:fillAfter 设置为true时，动画执行完后，View会停留在动画的最后一帧；默认为false；如果是动画集，需在<set>标签中设置该属性才有效
android:fillBefore 设置为true时，动画执行完后，View回到动画执行前的状态，默认即为true
android:fillEnabled 设置为true时，android:fillBefore的值才有效，否则android:fillBefore会被忽略

demo如下: 

资源文件位置:res/anim/anim_demo.xml   
资源文件代码：  
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:shareInterpolator="false"
    android:fillAfter="true">
    <alpha
        android:duration="500"
        android:interpolator="@android:anim/accelerate_interpolator"
        android:fromAlpha="0"
        android:toAlpha="1" />

    <translate
        android:duration="500"
        android:interpolator="@android:anim/linear_interpolator"
        android:fromXDelta="0"
        android:toXDelta="50%p"
        android:fromYDelta="0"
        android:toYDelta="50%p"
        android:startOffset="500"/>
</set>
```
java代码：

```
 private void scaleTranslateX(Button button){
        Animation animation = AnimationUtils.loadAnimation(this,R.anim.anim_demo);
        button.startAnimation(animation);
    }
```

旋转动画
---------------------------------------------------
旋转动画中有2个比较特殊的属性：
android:pivotX 旋转中心点的X坐标，纯数字表示相对于View本身左边缘的像素偏移量；带"%"后缀时表示相对于View本身左边缘的百分比偏移量；带"%p"后缀时表示相对于父View左边缘的百分比偏移量
android:pivotY 旋转中心点的Y坐标，纯数字表示相对于View本身顶部边缘的像素偏移量；带"%"后缀时表示相对于View本身顶部边缘的百分比偏移量；带"%p"后缀时表示相对于父View顶部边缘的百分比偏移量

demo如下(java代码省略)：
```
<?xml version="1.0" encoding="utf-8"?>
<rotate xmlns:android="http://schemas.android.com/apk/res/android"
    android:duration="4000"
    android:fromDegrees="0"
    android:toDegrees="360"
    android:pivotX="50%"
    android:pivotY="50%"
    android:startOffset="1000" >

</rotate>
```

平移动画
---------------------------------------
平移坐标的值可以有三种格式：从-100到100，以"%"结束，表示相对于View本身的百分比位置；如果以"%p"结束，表示相对于View的父View的百分比位置；如果没有任何后缀，表示相对于View本身具体的像素值。

缩放动画
---------------------------------------
缩放动画值：0.0表示缩放到没有，1.0表示正常无缩放，小于1.0表示收缩，大于1.0表示放大

透明度动画
-------------------------------------
透明值：0.0为全透明，1.0为不透明，默认为1.0

其他属性
---------------------------------------------
其他的详细属性见[view Animation Resource(API Guide)](https://developer.android.com/guide/topics/resources/animation-resource.html#View)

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

参考资料
-----------------------------------------------------------------------------
[属性动画与View动画区别(API Guide)](https://developer.android.com/guide/topics/graphics/prop-animation.html#property-vs-view)   
[Android View 动画(API Guide)](https://developer.android.com/guide/topics/graphics/view-animation.html)   
[Android View动画(Keegan小钢博客)](http://keeganlee.me/post/android/20151003)  
