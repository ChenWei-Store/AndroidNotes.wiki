#### MVP简介     
MVP是由MVC演化而来的一种架构。由于MVC的C层(Controller层，Activity/Fragment)同时承担了界面的更新和业务逻辑的处理，导致了C层过重，所以演化出了MVP架构来解决这个问题。在MVP架构中，Activity/Fragment只需要处理界面的更新操作，而业务逻辑专门由P层处理.

#### MVP    
M(数据层):用来处理相关的数据操作，比如数据库的存取，通过网络请求获取数据等    
V(视图层):将数据显示在界面中   
P(逻辑层):连接M和V层，将获取到的数据进行处理，然后传给V层更新界面      
注意区分MVP中的V与我们常说的View不是一样的。我们常说的View是指谷歌提供的android.view包下的View类，而MVP中的View是指抽象出来的与界面相关的业务逻辑。   

#### demo分析   
Google专门有提供一个关于MVP的[专题Demo](https://github.com/googlesamples/android-architecture)，我们可以通过这一个专题来学习如何使用MVP。    
##### Todo-mvp-base demo   
首先，我们看一下最基本的一个demo：[todo‑mvp](https://github.com/googlesamples/android-architecture/tree/todo-mvp/)    
![](https://github.com/ChenWei-Store/AndroidNotes/blob/master/img/mvp_demo.png)   
Contract：用于放置ViewInterface和PresenterInterface 
ViewInterface:抽象出的与界面更新相关的接口   
PresenterInterface:抽象出的与业务逻辑相关的接口     
PresenterImpl:实现PresenterInterface，主要用过data层获取数据，处理获取到的数据，然后通过ViewInterface更新界面    
Activity:用于管理Fragment以及创建PresenterImpl实例    
Fragment:实现ViewInterface     

##### Todo-mvp-databinding   
在[[Todo-mvp-databinding](https://github.com/googlesamples/android-architecture/tree/todo-databinding/)]中,引入了谷歌写的一个数据绑定库databinding。同时，写法也稍有不同。一种是在业务逻辑比较简单的情况下，把Presenter直接传给布局，在布局中绑定view的事件和数据。另一种是使用ViewModel和ActionHandler来分离Presenter中的view事件和布局中要用到的数据绑定，然后将ViewModel和ActionHandler传给布局来绑定事件和数据。    

##### Todo-mvp-RxJava
在[Todo-mvp-RxJava](https://github.com/googlesamples/android-architecture/tree/todo-mvp-rxjava/)中,只是使用了RxJava在presenter层处理业务逻辑。其他的并没有什么变化。    





