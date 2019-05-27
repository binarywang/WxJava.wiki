1. 先找到对应方法或类所在的jar包，通过在ide开发环境或在线搜索均可轻易获得；
1. 确认对应jar包是否确实已经部署到运行时环境中；
1. 检查本地项目对应的jar包版本，是否与本SDK所依赖的版本（[【点此处查看pom文件】](https://github.com/Wechat-Group/WxJava/master/pom.xml)）一致，一般来说是由于部分jar包版本过低导致；
1. 最常见的是：httpclient、commons-lang3、xstream等第三方jar包的版本过老，请检查并核实；
1. 手动在自己项目的pom文件中指定对应jar包maven依赖和正确的版本号。