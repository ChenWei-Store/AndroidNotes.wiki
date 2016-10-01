Android的属性动画   
================   
Android的属性动画允许你在某个特定的时间内通过多次改变一个对象的属性值来显示动画效果。  

属性动画中经常用到的参数
-----------------
Duration：动画的持续时间，默认是300ms，可使用谷歌官方提供的android.R.integer.config_mediumAnimTime、config_longAnimTime、config_shortAnimTime，也可以自定义时间。   
Time interpolation：时间差值器，主要用来定义某个属性值在duration期间的变化速率，默认是线性变化(LinearInterpolator)，
可使用官方提供的差值器，也可以自定义差值器。   
Repeat count and behavior:你可以指定动画的重复次数，可以是重复多次，也可以重复无限次（ValueAnimator.INFINITE），同时，你也可以指定动画如何重复，是从初始位置重新开始动画（ValueAnimator.RESTART），或者第i % 2 == 1次还原动画，第i % 2 == 0次从初始位置重新开始动画(ValueAnimator.REVERSE)。   
Animator sets：你可以将多种不同类型动画进行组合，然后在一个view上显示所有动画（支持同时显示，连续显示，延迟显示）。 


TypeEvaluator 和 Interpolators
---------------------------------------
TypeEvaluator:估值器，用来计算属性动画某个时刻的对应的具体属性值()  
Interpolators:差值器，用来控制动画变化的快慢（比如匀速，加速，减速，变速）

ValueAnimator
-----------------
ValueAnimator会根据你设置的属性值更改区间，在动画持续时间内逐渐把你设置的初始值更改到结束值。  
但是ValueAnimator并不会产生动画，只是计算出了需要设置的动画属性值。  
如果你想要产生动画效果，就要实现AnimatorUpdateListener，获取新的值并设置相应动画值。    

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
//        ObjectAnimator oa = ObjectAnimator.ofFloat(btn, "translationX", 0, 2000);
        ObjectAnimator oa = ObjectAnimator.ofFloat(btn, "alpha", 0, 1);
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

AnimatorSet
--------------------------



Animation Listeners
---------------------------


ViewPropertyAnimator和 Keyframe
------------------------------------




ViewGroups 布局更改动画
---------------------------------------







 




