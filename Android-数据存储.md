简介
-----------------------------
Android提供了一些存储的选项供你去保存应用数据。选择哪种保存数据的方式取决于你保存的数据需要多大的空间以及其他应用程序或者用户是否可以访问你保存的数据。

常用的数据保存方式
-----------------------------------------
1. SharedPreferences  
  保存键值对数据，数据是私有的
2. 数据库  
 在私有的数据库中有组织的保存数据。
3. 文件系统  
 * 内部存储  
   保存私有数据
 * 外部存储  
   保存公有数据
4. 网络连接   
  使用网络服务将数据保存在web中

私有数据用户在未刷机时无法访问，如果想让其他应用访问私有数据，可以使用内容提供程序让其他应用访问。    
外部存储分为公有的外部存储和私有的外部存储，公有的外部存储文件其他应用可以访问，私有的外部存储文件其他应用可以访问，但是这个目录下的文件对其他应用是无价值的。  
内部存储的数据和私有的外部存储数据在卸载应用后会被删除，而公有的外部存储数据不会被删除。  

SharedPreferences
---------------------------------------------------
SharedPreferences 可以保存和取出私有的键值对数据(键为string类型，值为booleans, floats, ints, longs, strings类型数据)，所有的sharedPreferences文件以xml格式存储。  

一共有3种方法获取sp实例，唯一的不同与SharedPreferences文件名有关，经常使用的是可以自己指定sp文件名的方法。
获取SharedPreferences实例：
 1. appContext.getSharedPreferences()
  该方法可以自定义sp文件名 
 2. activity.getPreferences() 
  该方法创建的sp文件名默认为Activity名，必须在Activity中才能使用
 3. PreferenceManager.getDefaultSharedPreferences()
   该方法创建的sp文件名默认为包名加"_pref"后缀。
 
SharedPreferences封装的工具类如下：  
```
public class SharPrefUtils {
    private static  SharPrefUtils sharPrefUtils;
    private Context appContext;

    private SharPrefUtils(Context context){
        appContext = context.getApplicationContext();
    }



    public static SharPrefUtils getInstance(Context context){
        if(sharPrefUtils == null){
            synchronized (SharPrefUtils.class){
                if(sharPrefUtils == null){
                    sharPrefUtils = new SharPrefUtils(context);
                }
            }
        }

        return sharPrefUtils;
    }

    /**
     * 保存String值
     * @param fileName
     */
    public void putString(String fileName, HashMap<String,String> keyValuePairs){
        SharedPreferences.Editor editor = getEditor(fileName);

        ArrayList<String> keys = getHashMapKeys(keyValuePairs);
        for(String key: keys) {
            editor.putString(key, keyValuePairs.get(key));
        }

        editor.commit();
    }

    /**
     *获取String值
     * @param fileName
     * @param key
     * @return
     */
    public String getString(String fileName, String key){
        SharedPreferences sharPref = appContext.getSharedPreferences(fileName, Context.MODE_PRIVATE);
        return sharPref.getString(key,null);
    }

    /**
     * 移除某个键值对
     * @param fileName
     * @param key
     */
    public void remove(String fileName, String key){
        SharedPreferences.Editor editor = getEditor(fileName);
        editor.remove(key);
        editor.commit();

    }

    /**
     * 移除sp文件的所有键值对
     * @param fileName
     */
    public void clear(String fileName){
        SharedPreferences.Editor editor = getEditor(fileName);
        editor.clear();
        editor.commit();
    }

    /**
     * sp文件中是否包含该键值对
     * @param fileName
     * @param key
     * @return
     */
    public boolean contains(String fileName,String key){
        SharedPreferences sp = appContext.getSharedPreferences(fileName, Context.MODE_PRIVATE);
        return  sp.contains(key);

    }

    /**
     * 获取文件下的所有键值对
     * @param fileName
     * @return
     */
    public Map<String,?> getAll(String fileName){
        SharedPreferences sp = appContext.getSharedPreferences(fileName, Context.MODE_PRIVATE);
        return sp.getAll();
    }

    /**
     * 删除sp文件
     */
    public void deleteSpFile(String fileName){
        String internalStoragePath = appContext.getFilesDir().getParent();
        StringBuilder builder = new StringBuilder(internalStoragePath);
        builder.append("/shared_prefs/")
                .append(fileName)
                .append(".xml");

        File spFile = new File(builder.toString());
        spFile.delete();
    }

    private SharedPreferences.Editor getEditor(String fileName){
        SharedPreferences sharPref = appContext.getSharedPreferences(fileName, Context.MODE_PRIVATE);
        return sharPref.edit();
    }

    private ArrayList<String> getHashMapKeys(HashMap<String,?> keyValuePairs){
        ArrayList<String> keys = new ArrayList<>();
        for(String key: keyValuePairs.keySet()){
            keys.add(key);
        }
        return keys;
    }

}

```
内部存储
---------------------------------------------


外部存储
---------------------------------------------


数据库
----------------------------------------------
