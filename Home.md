
## AI 项目导览（DeepWiki）

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/binarywang/WxJava)

[DeepWiki](https://deepwiki.com/binarywang/WxJava) 基于 WxJava 源码自动生成项目概览、模块关系、架构图和源码索引，适合快速了解项目整体结构，或通过 **Ask Devin** 提问探索代码。

> DeepWiki 内容由 AI 自动生成，可能与最新代码或人工维护文档存在差异。涉及 API 用法、版本兼容性和生产配置时，请以源码、README 及本 Wiki 的模块文档为准。

## 各模块开发文档
1. [微信公众号(mp) （包含网页授权、网站登录等相关接口）](0_%E5%85%AC%E4%BC%97%E5%8F%B7%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3)
1. [企业微信(cp)](0_%E4%BC%81%E4%B8%9A%E5%8F%B7%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3)
1. [微信支付(pay) ](0_%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3)
1. [微信开放平台(open)](0_%E5%BE%AE%E4%BF%A1%E5%BC%80%E6%94%BE%E5%B9%B3%E5%8F%B0%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3)
1. [微信小程序(miniapp)](0_%E5%B0%8F%E7%A8%8B%E5%BA%8F%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3)
1. [视频号/微信小店(channel)](0_%E8%A7%86%E9%A2%91%E5%8F%B7_%E5%BE%AE%E4%BF%A1%E5%B0%8F%E5%BA%97%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3)

## 常见异常问题的解决办法

1. [加解密时出现`Illegal key size`异常的处理办法](./加解密的异常处理办法)
1. [发生`java.security.KeyException`的解决办法](./java.security.KeyException)
1. [出现`NoClassDefFoundError`、`NoSuchFieldError`、`NoSuchMethdError`或`ClassNotFoundException`的解决办法](./NoClassDefFoundError%E3%80%81NoSuchMethodError%E6%88%96ClassNotFoundException%E7%AD%89%E5%BC%82%E5%B8%B8%E7%9A%84%E8%A7%A3%E5%86%B3%E5%8A%9E%E6%B3%95)
1. [升级 `commons-codec` 至 1.13 版本后,加解密时出现 `java.lang.IllegalArgumentException: Last encoded character (before the paddings if any) is a valid base 64 alphabet but not a possible value. Expected the discarded bits to be zero.` 异常的解决办法](https://github.com/binarywang/WxJava/issues/1454)
1. [org.xml.sax.SAXNotRecognizedException: unrecognized feature](https://github.com/binarywang/WxJava/issues/1734)
1. [小程序解密有关信息时出现JsonSyntaxException异常时请参考这里](https://github.com/binarywang/WxJava/issues/359)，或者[查看官方文档相关说明](https://developers.weixin.qq.com/miniprogram/dev/framework/open-ability/signature.html)，或者https://www.cnblogs.com/guansixu/articles/6484872.html
1. [微信小程序更新wx.getUserProfile，无法获取到小程序用户信息](https://github.com/binarywang/WxJava/issues/2069#top)
1. [微信小程序支持多账号的解决办法，其他项目支持多账号同理](https://github.com/binarywang/weixin-java-miniapp-demo/blob/master/src/main/java/com/github/binarywang/demo/wx/miniapp/config/WxMaConfiguration.java)，多账号[请参考](https://github.com/binarywang/WxJava/tree/develop/others/weixin-java-config)
1. [企业微信集群部署，accessToken失效解决方案：共享accessToken到redis，其他同理](https://github.com/binarywang/weixin-java-cp-demo/blob/master/src/main/java/com/github/binarywang/demo/wx/cp/config/mutil/WxCpConfiguration.java)，或者[请参考](https://github.com/binarywang/WxJava/issues/2753)[这里](https://github.com/binarywang/WxJava/issues/2594)

## 其他常见问题
1. **在微信后台设置安全域名时，注意不要将http等字符带入，首先要理解域名的含义，应该是`www.abcde.com`类似这样的**
1. [WxConsts常用常量定义](http://binary.ac.cn/weixin-java-common-javadoc/me/chanjar/weixin/common/api/WxConsts.html)
1. [Http框架的选用说明](http%E6%A1%86%E6%9E%B6%E7%9A%84%E9%80%89%E7%94%A8%E8%AF%B4%E6%98%8E)
1. [HttpClient参数配置（寻找超时等相关参数设置方法的，请点击进入）](HttpClient相关参数的设置方法)
1. [对Maven不熟的，建议学习此视频](http://www.imooc.com/learn/443)
1. [几个内网端口映射（穿透）服务网站(可以实现将内网服务暴露给外网访问)](%E5%87%A0%E4%B8%AA%E5%86%85%E7%BD%91%E7%AB%AF%E5%8F%A3%E6%98%A0%E5%B0%84%E6%9C%8D%E5%8A%A1%E7%BD%91%E7%AB%99)
1. [SDK 针对微信 正向代理和反向代理支持](SDK-%E9%92%88%E5%AF%B9%E5%BE%AE%E4%BF%A1-%E6%AD%A3%E5%90%91%E4%BB%A3%E7%90%86%E5%92%8C%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E6%94%AF%E6%8C%81)
1. [下载maven jar包出现问题时请设置maven镜像库](%E4%B8%8B%E8%BD%BDmaven-jar%E5%8C%85%E5%87%BA%E7%8E%B0%E9%97%AE%E9%A2%98%E6%97%B6%E8%AF%B7%E8%AE%BE%E7%BD%AEmaven%E9%95%9C%E5%83%8F%E5%BA%93)
1. [Emoji表情字符存储有问题，或者遇到保存字符串到数据库里出现`\xF0\x9F\x92\x94`类似问题时，请尝试使用这个工具，或者自行修改数据库存储编码为utf8mb4](https://github.com/binarywang/java-emoji-converter)
1. [httpclient 4.3.1 版本有bug，请不要使用](httpclient-4.3.1-%E7%89%88%E6%9C%AC%E6%9C%89bug-%E8%AF%B7%E4%B8%8D%E8%A6%81%E4%BD%BF%E7%94%A8)
1. [Session](WxSession)
1. [配置日志](配置日志)
1. [消息排重](消息排重)

## 开发中常见问题
1. [项目无法通过build-java.lang.AssertionError](./打包出现异常java.lang.AssertionError)

## 其他信息
之前使用老版本，升级新版本的同学请注意，为规范代码， 部分代码做了重构，命名发生变化，具体如下：
1. `WxMpInMemoryConfigStorage` => `WxMpDefaultConfigImpl`；
2. `WxCpInMemoryConfigStorage` => `WxCpDefaultConfigImpl`；
3. `WxCpJedisConfigStorage` => `WxCpRedisConfigImpl`；
4. `WxCpTpInMemoryConfigStorage` => `WxCpTpDefaultConfigImpl`；
5. `WxMaInMemoryConfig` => `WxMaDefaultConfigImpl`；
6. `WxMaInRedisConfig` => `WxMaRedisConfigImpl`；
7. `WxMpInRedisConfigStorage` => `WxMpRedisConfigImpl`
8. `WxMpOAuth2AccessToken` => `WxOAuth2AccessToken`

------------------------
**后记：没错！正如你所发现的，该文档可以随便编辑，但请手下留情，不要作恶，只修改或添加你认为有用的东西，任何修改都留有记录！请谨慎修改！！！**
