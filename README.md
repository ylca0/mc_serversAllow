

# mc_serversAllow

破解我的世界禁止多人游戏的限制

# 原理

使用javassist动态修改字节码。详细内容参考个人博客：
[Minecraft禁止多人游戏破解 | YLCao's Blog](http://ylcao.top/2023/06/09/Minecraft%E7%A6%81%E6%AD%A2%E5%A4%9A%E4%BA%BA%E6%B8%B8%E6%88%8F%E7%A0%B4%E8%A7%A3/)

构建后的 jar 可用作 Java Agent，入口类为 `org.example.PremainTest`。
