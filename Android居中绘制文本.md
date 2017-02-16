1.Android文本的显示标准   
如下图所示: 


Top : baseline到文本顶部的最大的距离    
Ascent : baseline到文本顶部的推荐距离  
Descent : baseline到文本底部的推荐距离  
Bottom : baseline到文本底部的最大距离  
Leading : 两行文本之间推荐的额外距离，一般为0   
2.获取上述数值的方法:  
创建Paint实例并设置textsize大小后，通过getFontMetrics()方法获取FontMetrics实例，该实例中存储了上面提到的数值.    
```  
mPaint.setTextSize(textSize);                                 
Paint.FontMetrics fontMetrics= mPaint.getFontMetrics();                
```           
3.水平居中   
方法1：  
`  
mPaint.setTextAlign(Paint.Align.CENTER);     
`   
方法2:先通过Paint实例获取文本宽度，然后进行相应的计算.通过下面的方法获取宽度  
`    
mPaint.measureText(string);    
`   
4竖直方向居中。   
textHeight = Math.abs((descent - (Math.abs(ascent) + descent) / 2)) = (Math.abs(fontMetrics.ascent)-fontMetrics.descent)/2;   
上式算出来的是当距离baseline的高度为textHeight 时，文本是竖直居中的.   

5居中代码
```  
mPaint.setTextSize(textSize);   
Paint.FontMetrics fontMetrics= mPaint.getFontMetrics();    
float textHeight = (Math.abs(fontMetrics.ascent)-fontMetrics.descent)/2;   
canvas.drawText(showStr,0,textHeight,mPaint);    

```  