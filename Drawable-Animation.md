简介
--------------------------------
设置一系列的drawable 资源文件，然后所有图片按顺序切换图片。

demo如下:

资源文件目录:res/drawable/filename.xml
```
<?xml version="1.0" encoding="utf-8"?>
<animation-list xmlns:android="http://schemas.android.com/apk/res/android"
    android:oneshot="true">
    <item
        android:drawable="@drawable/a"
        android:duration="500" />
    <item
        android:drawable="@drawable/b"
        android:duration="500" />
    <item
        android:drawable="@drawable/c"
        android:duration="500" />
    <item
        android:drawable="@drawable/d"
        android:duration="500" />
</animation-list>
```

java代码：
```
  ImageView imgv = (ImageView)findViewById(R.id.imgv);
  imgv.setBackgroundResource(R.drawable.drawable_anim_demo);
  ( (AnimationDrawable) imgv.getBackground() ).start();
```
参考资料
-----------------
[Drawable Animation(API Resource Guide)](https://developer.android.com/guide/topics/resources/animation-resource.html#Frame)  
[Drawable Resource(API Guide)](https://developer.android.com/guide/topics/graphics/drawable-animation.html)

