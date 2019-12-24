从JDK 9开始，一些与安全相关的默认值已更改。
JCE管辖权政策文件默认为无限制
如果您的应用程序以前需要Java Cryptography Extension（JCE）Unlimited Strength Jurisdiction Policy Files，那么您不再需要下载或安装它们。它们包含在JDK中，默认情况下处于激活状态。

如果您的国家/地区或用途需要更严格的策略，则仍然可以使用有限的Java加密策略文件。

如果默认情况下提供的任一策略文件都不满足要求，则可以自定义这些策略文件以满足您的需求。

请参阅文件中的crypto.policySecurity属性<java-home>/conf/security/java.security，或<cite style="box-sizing: border-box;">Java Platform，Standard Edition Security Developer's Guide</cite>中的Cryptographic Strength Configuration