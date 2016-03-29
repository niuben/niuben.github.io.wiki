**HTML代码**  
<pre>
&lt;td class="w-20"&gt;
     &lt;span class="download"&gt;    
             &lt;a href="http://yuntu.amap.com/api/table/56978c62305a2a2fb91c467d/export?v=1&amp;cid=1&amp;type=1&amp;zip=0" id="table-remove-56978c62305a2a2fb91c467d" target="download" data-cnzz="我的地图下载"&gt;下载&lt;/a&gt;   |   
             &lt;a href="javascript:void(0)" id="table-remove-56978c62305a2a2fb91c467d" class="remove" data-cnzz="我的地图删除"&gt;删除&lt;/a&gt;  |    
     &lt;/span&gt;
     &lt;a class="update" href="//yuntu.amap.com/datamanager/table.html?action=update&amp;tableid=56978c62305a2a2fb91c467d" data-cnzz="进入地图"&gt;进入地图&lt;/a&gt;
&lt;/td&gt;
</pre>
**TD css样式**
<pre>
table td {
    height: 55px;
    line-height: 55px;
    border-bottom: 1px solid #e0e0e0;
    font-size: 16px;
    color: #666;
    text-align: center;
    overflow: hidden;
}
</pre>
**span css样式**
<pre>
 span.download {
    display: none;
    position: absolute;
    top: 50%;
    left: 50%;
    margin-top: -15px;
    margin-left: -115px;
    width: 90px;
    height: 30px;
    line-height: 30px;
    color: #0091ff;
}
</pre>
**Mac上文字不对齐主要原因是TD的line-height是个奇数无法被2整除；解决方案是让行高成为一个偶数。**