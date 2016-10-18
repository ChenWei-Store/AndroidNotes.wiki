1.最简单的用法     
res/values/strings.xml 
```
 <string name="base">stringResource</string>
```
代码  
```
((TextView)findViewById(R.id.base_tv)).setText(getString(R.string.base));
```
2.字符串资源中显示 '
res/values/strings.xml 
```
 <string name="base">I \'m a student</string>
```
代码  
```
((TextView)findViewById(R.id.introduction_tv)).setText(getString(R.string.introduction));
```

3.字符串资源中设置空格   
res/values/strings.xml 
```
<string name="space">1234&#160;&#160;&#160;&#160;5678 </string>
<string name="space">"1234         5678" </string>
```
代码部分与上面类似  
4.格式化字符串资源 
res/values/strings.xml 
```
 <string name="date_space">日期:%1$s &#160;时间:%2$s</string>
```
代码
```
  TextView dateSpaceTv = (TextView)findViewById(R.id.date_space_tv);
  String date2 = String.format(getResources().getString(R.string.date_space),
                "2016/5/30", "18:40:20");
  dateSpaceTv.setText(date2);
```
5.使用html标记设置斜体/粗体/下划线/文本颜色
res/values/strings.xml 
```
  <string name="goods_price_color2">
        <![CDATA[
            <b>商品:</b>%1$s &#160;
            <font color=\'#28b5f5\'><i>价格:$%2$s</i></font>
        ]]>
    </string>
```
代码
```
TextView goodsPriceColorTv2 = (TextView)findViewById(R.id.goods_price_color_tv2);
String resText =  String.format(getResources().getString(R.string.goods_price_color2),
        "Google PX", "649");
goodsPriceColorTv2.setText(Html.fromHtml(resText));
```
