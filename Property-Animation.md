简介
----------------------  
Android的属性动画允许你在某个特定的时间内通过多次改变一个对象的属性值来显示动画效果。  

属性动画中经常用到的参数
-----------------
Duration：动画的持续时间，默认是300ms，可使用谷歌官方提供的android.R.integer.config_mediumAnimTime、config_longAnimTime、config_shortAnimTime，也可以自定义时间。   
Time interpolation：时间差值器，主要用来定义某个属性值在duration期间的变化速率，默认是线性变化(LinearInterpolator)，
可使用官方提供的差值器，也可以自定义差值器。   
Repeat count and behavior:你可以指定动画的重复次数，可以是重复多次，也可以重复无限次（ValueAnimator.INFINITE），同时，你也可以指定动画如何重复，是从初始位置重新开始动画（ValueAnimator.RESTART），或者第i % 2 == 1次反向执行动画，第i % 2 == 0次从初始位置重新开始动画(ValueAnimator.REVERSE)。   
Animator sets：你可以将多种不同类型动画进行组合，然后在一个view上显示所有动画（支持同时显示，连续显示，延迟显示）。 


TypeEvaluator 和 Interpolators
---------------------------------------
TypeEvaluator:估值器，用来计算属性动画某个时刻的对应的具体属性值 
Interpolators:差值器，用来控制动画变化的快慢（比如匀速，加速，减速，变速）


常见的估值器：  
IntEvaluator：属性的值类型为int
FloatEvaluator：属性的值类型为float
ArgbEvaluator：属性的值类型为十六进制颜色值  
TypeEvaluator：一个接口，可以通过实现该接口自定义Evaluator


常见的差值器：  
AccelerateInterpolator　　　　　 加速，开始时慢中间加速  
DecelerateInterpolator　　　 　　减速，开始时快然后减速  
AccelerateDecelerateInterolator　先加速后减速，开始结束时慢，中间加速  
AnticipateInterpolator　　　　　 反向 ，先向相反方向改变一段再加速播放  
AnticipateOvershootInterpolator　 反向加回弹，先向相反方向改变，再加速播放  
BounceInterpolator　　　　　　　 跳跃，快到目的值时值会跳跃  
CycleIinterpolator　　　　　　　　循环，动画循环一定次数，值的改变为一正弦函数  
LinearInterpolator　　　　　　　　线性，线性均匀改变  
OvershottInterpolator　　　　　　 回弹，最后超出目的值然后缓慢改变到目的值    
  
ValueAnimator
-----------------
ValueAnimator会根据你设置的属性值更改区间，在动画持续时间内逐渐把你设置的初始值更改到结束值。  
但是ValueAnimator并不会产生动画，只是计算出了需要设置的动画属性值。  
如果你想要产生动画效果，就要实现AnimatorUpdateListener，获取新的值并设置更新当前的最新值。    

demo如下
 ```
   private void startValueAnimation(){
        int duration = getResources().getInteger(android.R.integer.config_longAnimTime);
        ValueAnimator va =  ValueAnimator.ofInt(0, 200);
        va.setDuration(duration);
        //无效方法
        va.setTarget(tv);
        //设置重复的次数，实际执行动画的次数为重复的次数+1
        va.setRepeatCount(1);
        //设置重复的模式，由0 - 200 再由 200 - 0
        va.setRepeatMode(ValueAnimator.REVERSE);
        va.addUpdateListener(new ValueAnimator.AnimatorUpdateListener() {
            @Override
            public void onAnimationUpdate(ValueAnimator animation) {
                int value = (int)animation.getAnimatedValue();
                Log.e("value", "value:" + value);
                //通过更新tv的属性值达到动画效果
                tv.setTranslationX(value);
            }
        });

        va.start();
    }
```


ObjectAnimator
------------------------
ObjectAnimator是ValueAnimator的子类，他是在ValueAnimator的基础上添加了相应的动画实现，所以不需要你自己   
专门再去实现相应的动画代码。    

demo如下
```
    private void translateX(Button btn){
        long duration = getResources().getInteger(android.R.integer.config_shortAnimTime);

        // propertyName必须是view中的属性，ofXXX取决于propertyName属性的数据类型。
        ObjectAnimator oa = ObjectAnimator.ofFloat(btn, "translationX", 0, 200);
       // ObjectAnimator oa = ObjectAnimator.ofFloat(btn, "alpha", 0, 1);
        oa.setDuration(duration);
        //平均速度差值器
        oa.setInterpolator(new LinearInterpolator());

        //重复次数，实际动画次数为重复次数+1
        //如果值为ValueAnimator.INFINITE，则是无限次
        oa.setRepeatCount(3);

        //REVERSE效果是滑动到右边(第一次),滑动回原来位置(第一次重复)，滑动到右边(第二次重复)
        //RESTART效果是滑动到右边(第一次),瞬间回到初始位置，滑动到右边(第一次重复),一直重复上一步骤
        oa.setRepeatMode(ValueAnimator.REVERSE);

        //api18添加的属性
        oa.setAutoCancel(true);

        oa.start();
    }
```
使用ObjectAnimator必须满足的条件(在对象实例Object上作用propertyName属性产生动画)：   
                                                        
1. Object实例必须要有setPropertyName()方法。    
如果没有的话，可以添加set()方法，或者通过包装类实现，或者使用ValueAnimator自己写相关的动画代码。   
                                                                                    
2. propertyName是什么数据类型的，就调用相应数据类型的ObjectAnimator静态方法生成ObjectAnimator实例。   
比如上面的demo中translationX是float类型的变量，所以你只能调用ofFloat()方法生成ObjectAnimator实例。 
                                                                    
3. Object实例中必须要有getPropertyName()方法。   
当你想从当前的位置开始动画时，可以设置一个PropertyValue值作为endPropertyValue值，而startPropertyValue是调用getPropertyName()方法获得的值。  
 
4. 在有些时候，你需要在AnimatorUpdateListener监听器的 onAnimationUpdate()方法中调用invalidate() 方法来强制重绘界面。  


AnimatorSet
--------------------------
当我们需要在某个或多个对象上组合动画时，可以使用该类来实现。多个动画可以同时播放，也可以按先后顺序播放动画。同时，多个动画也可以在开始后延迟几秒执行，（动画与动画间不能延迟执行）  

demo如下
```
private void translateXY(Button btn){
        int time = getResources().getInteger(android.R.integer.config_mediumAnimTime);

        ObjectAnimator translateY = ObjectAnimator.ofFloat(btn,"translationY",0,400);
        translateY.setRepeatCount(0);
        translateY.setRepeatMode(ValueAnimator.REVERSE);

        ObjectAnimator translateX = ObjectAnimator.ofFloat(btn,"translationX",0,400);
        translateX.setRepeatCount(1);
        translateX.setRepeatMode(ValueAnimator.REVERSE);

        AnimatorSet as = new AnimatorSet();
        as.setDuration(time);

        //多个动画同时播放
//        as.playTogether(translateX,translateY);
        //2个动画同时播放
//        as.play(translateX).with(translateY);
        //translateX -> translateY
//        as.play(translateY).after(translateX);
        //translateY -> translateX
//        as.play(translateY).before(translateX);
        //在3000ms后执行动画translateY -> translateX
//        as.play(translateY).after(3000).before(translateX);


        as.setStartDelay(2000);
        as.playTogether(translateY,translateX);
        as.start();
    }
```



ViewPropertyAnimator
------------------------------------
ViewPropertyAnimator是Android 3.1引入的类，他也可以实现同一个view同时播放不同的几个动画

demo如下
```
  private void translateXY(Button button){
        int duration = getResources().getInteger(android.R.integer.config_longAnimTime);

        PropertyValuesHolder translationX =
                PropertyValuesHolder.ofFloat("translationX",200);

        PropertyValuesHolder translationY =
                PropertyValuesHolder.ofFloat("translationY",200);

        ObjectAnimator translateXY = ObjectAnimator.
                ofPropertyValuesHolder(button,translationX, translationY);

        translateXY.setDuration(duration);
        translateXY.setRepeatCount(3);
        translateXY.setRepeatMode(ObjectAnimator.REVERSE);

        translateXY.start();
    }
```

还有一种简便的写法,但这种写法不能直接设置重复次数和重复类型。

demo如下
```
 private void translateXY2(Button button){
        int duration = getResources().getInteger(android.R.integer.config_longAnimTime);

        button.animate()
                .translationX(200)
                .translationY(200)
                .setDuration(duration)
                .setListener(new AnimatorListenerAdapter() {
                    @Override
                    public void onAnimationEnd(Animator animation) {
                        super.onAnimationEnd(animation);
                    }
                })
                .start();
    }
```
Keyframes
---------------------------------------
Keyframes是一组时间/值对，在动画的指定持续时间中，你可以通过指定时间参数把动画的持续时间分割成几段，  
每一段动画都可以设置差值器和每一段的endPropertyValue。（时间值是0-1f之间的值）。

demo如下
```
 private void animation(){
        int duration = getResources().getInteger(android.R.integer.config_longAnimTime);

        Keyframe kf = Keyframe.ofFloat(0.4f,100);

        Keyframe kf2 = Keyframe.ofFloat(0.8f,300);
        kf2.setInterpolator(new AccelerateDecelerateInterpolator());
        Keyframe kf3 = Keyframe.ofFloat(1f,500);

        PropertyValuesHolder pvh = PropertyValuesHolder.ofKeyframe("translationX", kf, kf2, kf3);

        PropertyValuesHolder pvh2 = PropertyValuesHolder.ofKeyframe("translationY", kf, kf2, kf3);
        ObjectAnimator oa = ObjectAnimator.ofPropertyValuesHolder(btn, pvh, pvh2);
        oa.setRepeatCount(2);
        oa.setRepeatMode(ValueAnimator.REVERSE);
        oa.setDuration(duration);

        oa.start();
    }
```


Animation Listeners
---------------------------
与属性动画有关的监听器一共有3个。一个是在Animator value值更新时回调的接口AnimatorUpdateListener，一个是描述动画执行整个过程的接口AnimatorListener以及实现AnimatorListener接口的抽象类AnimatorListenerAdapter。  

    
AnimatorUpdateListener接口中只有一个方法onAnimationUpdate()，在Animator value值更新时回调。  
AnimatorListener有四个方法，分别在动画启动，结束，取消执行，以及重复执行时回调相应的方法。  
当我们只需要实现AnimatorListener某个方法时，可以实现AnimatorListenerAdapter代替实现AnimatorListener接口，如果你要实现AnimatorListener中的所有方法，那么使用AnimatorListener接口。


参考资料
------------------------------
[属性动画(API Guide)](https://developer.android.com/guide/topics/graphics/prop-animation.html)





 




