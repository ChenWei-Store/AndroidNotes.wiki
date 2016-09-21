Android的属性动画   
================   
Android的属性动画允许你在某个特定的时间内通过多次改变一个对象的属性值来显示动画。  

属性动画中经常用到的
-----------------
Duration：动画的持续时间，默认是300ms，可使用谷歌官方提供的android.R.integer.config_mediumAnimTime、config_longAnimTime、config_shortAnimTime，也可以自定义时间。   
Time interpolation：时间差值器，主要用来定义某个属性值在duration期间的变化速率，默认是线性变化(LinearInterpolator)，
可使用官方提供的差值器，也可以自定义差值器。   
Repeat count and behavior:你可以指定动画的重复次数，可以是重复多次，也可以重复无限次（ValueAnimator.INFINITE），同时，你也可以指定动画如何重复，是从初始位置重新开始动画（ValueAnimator.RESTART），或者第i % 2 == 1次还原动画，第i % 2 == 0次从初始位置重新开始动画(ValueAnimator.REVERSE)。   
Animator sets：你可以将多种不同类型动画进行组合，然后在一个view上显示所有动画（支持同时显示，连续显示，延迟显示）。




 




