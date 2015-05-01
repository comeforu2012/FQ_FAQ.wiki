### 说明：
* 禁用**WebRTC**功能可以防止真实ip泄漏。
* 较低版本的火狐Firefox并不带WebRTC功能。

### 禁用方法：
* 火狐地址栏打开**about:config**，搜索**media.peerconnection.enabled**，找到该项双击它，让它的值显示为**false**即禁用了WebRTC。

### 测试ip：
* 以下几个网站可测试WebRTC
 * http://whoer.net/extended
 * http://ipleak.net/
 * https://diafygi.github.io/webrtc-ips/