####MVP简介
MVP是由MVC演化而来的一种架构。由于MVC的C层(Controller层，Activity/Fragment)同时承担了界面的更新和业务逻辑的处理，导致了C层过重，所以演化出了MVP架构来解决这个问题。在MVP架构中，Activity/Fragment只需要处理界面的更新操作，而业务逻辑专门由P层处理.

####MVP
M(数据层):用来处理相关的数据操作，比如数据库的存取，通过网络请求获取数据等    
V(视图层):将数据显示在界面中   
P(逻辑层):连接M和V层，将获取到的数据进行处理，然后传给V层更新界面    
####demo分析
Google专门有提供一个关于MVP的[专题Demo](https://github.com/googlesamples/android-architecture)，我们可以通过这一个专题来学习如何使用MVP。    
首先，我们看一下[todo‑mvp](https://github.com/googlesamples/android-architecture/tree/todo-mvp/)    
![](https://github.com/ChenWei-Store/AndroidNotes/blob/master/img/mvp_demo.png)


