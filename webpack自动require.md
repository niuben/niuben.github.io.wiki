开发时经常会手动引用一些模块，其实webpack支持自动增加require；需要一个插件来完成这个功能。
插件ProvidePlugin：
<pre>
new webpack.ProvidePlugin({
   Store: __dirname + "/src/models/store.js"
})
</pre>