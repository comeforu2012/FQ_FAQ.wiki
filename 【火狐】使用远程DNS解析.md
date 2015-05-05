### 说明：
* 设置火狐Firefox远程DNS解析可以防止DNS污染。

### 设置方法：
* 在火狐地址栏输入about:config，回车打开火狐的自定义配置页，搜索network.proxy.socks_remote_dns，如果它的值是false就双击它，让值变成true，这样就表示启用了远程DNS解析。