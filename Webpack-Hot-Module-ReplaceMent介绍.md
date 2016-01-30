## Hot Module ReplaceMent介绍
Webpack的Hot Module ReplaceMent（后面简称HMR）是一个很酷的功能。它可以在不刷新页面情况下，实时更新修改过模块。这在开发中带来极大的便利。特别对模块调用关系复杂、层级比较深的WebApp。因为有些模块需要经过多次交互才能展示出来，有了HMR功能后修改代码不用再重新操作一遍。如果想使用上这个HMR功能，需要使用webpack-dev-server调试服务器和在代码中加上module.hot.accept等逻辑。下面具体说一下。

## webpack-dev-server按照
webpack-dev-server是用于webpack项目调试小型静态服务器。具体监听文件变化自动刷新、代理路径、热替换等功能；  
* 安装命令：`npm install -g webpack-dev-server`  
* 启动命令：`webpack-dev-server`  
* 支持HMR功能启动命令：`webpack-dev-server --hot`  
另一种支持HMR功能方式是在webpack.config.js中加入HotModuleReplacementPlugin插件；

## HMR运行的原理  
![webpack官方文档上的图](http://webpack.github.io/assets/HMR.svg)  
上面这张图是引用Webpack官方文档中的图。每个圆形代表是一个代码模块module、