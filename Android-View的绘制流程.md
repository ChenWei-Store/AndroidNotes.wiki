1. setContentView开始跟踪(AppCompactActivity类)
2. ```   
   @Override                                   
    public void setContentView(@LayoutRes int layoutResID) {                           
        getDelegate().setContentView(layoutResID);                     
    }    
```         
 getDelegate()获得的实例在不同的sdk版本手机中是不同的.
```  
private static AppCompatDelegate create(Context context, Window window,  
            AppCompatCallback callback) {    
        final int sdk = Build.VERSION.SDK_INT;    
        if (BuildCompat.isAtLeastN()) {    
            return new AppCompatDelegateImplN(context, window, callback);   
        } else if (sdk >= 23) {  
            return new AppCompatDelegateImplV23(context, window, callback);  
        } else if (sdk >= 14) {
            return new AppCompatDelegateImplV14(context, window, callback);  
        } else if (sdk >= 11) {
            return new AppCompatDelegateImplV11(context, window, callback);  
        } else {   
            return new AppCompatDelegateImplV9(context, window, callback);   
       }  
    }    
```  
实际上调用setContentView方法的类AppCompatDelegateImplV9，其他类都是继承了该类的方法