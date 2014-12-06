**注：**如果浏览器页面上出现“Over Quota”，那是流量没了，使用下面的方法也没有用，可以试试刷新页面，还不行就等到下午三点流量恢复后再用，或者去**[软件的更新页](https://github.com/comeforu2012/truth/wiki/FirefoxPlus)**看看有没有新版发布。

**不能用了怎么办？**【由于本软件使用谷歌服务器做跳板，而大陆防火墙对谷歌又持续封锁，所以我在软件内添加的那些谷歌服务器ip隔段时间可能就不好用了，不过不用担心，谷歌有海量ip，只需要按照下面的方法搜一些可用的就行了。下面的方法实际操作过程只需要几分钟，一点也不难。】

**什么样的情况可以使用以下的方法？**比如：1、被封网站能打开，但是速度非常慢。2、被封网站打不开，火狐浏览器窗口显示“无法连接到代理服务器”，GoAgent软件窗口内，就是那个黑色窗口内出现大量的黄字，不是网址形式的黄字，而是ip地址，比如下图这样的：

![](https://msafyw.bl3301.livefilestore.com/y2mGz2tLQrMVkH0T3cHXqrExRExRaqisMf_AIxLMllM0YbI-LB9pTdMGEMqcFJyYxU8PYRLEVztU8MrDBAEgqPzTiXvGifigz2TdeBXKc9ky1fhni163kWR4hKSQy2jje4D/image001.png?psid=1)

如果是类似上图这样的情况就可以使用下面的方法来解决。【少量的此类黄字如果不影响使用，那没关系。一点黄字没有，很难】

**首先，**关闭已经打开的浏览器和黑色的GoAgent软件窗口，关闭占用带宽的其它软件。然后按照下面步骤操作。

**（一）**打开Agent文件夹，双击运行里面的GoGo.exe，圆形蓝色图标那个就是，双击后会打开软件窗口（如下图）
【如果你的系统是XP，没有打开下图的软件窗口，而是提示“应用程序正常初始化失败”，说明你系统需要安装Microsoft .NET Framework 2.0的环境支持，详见我空间的这篇日志：https://github.com/comeforu2012/FQ_FAQ/wiki/2%E3%80%81GoGo%E6%89%93%E4%B8%8D%E5%BC%80】

![](https://msafyw.bl3301.livefilestore.com/y2mm9NgYuvy51fgEYvdsUW_Z7yEanT1e9bPCKJ5IVF5dOff7m5T2wpGGLB-rajMmwAmRBLxds7IHGcIhYrIlLJ9XjpnX3BUiJYFgFFds754ijqvSarCg5uV8hE-8fbR9GMW/image003.png?psid=1)

上图中，点击左上方的**“开始随机测试”**，会弹出如下图：

![](https://msafyw.bl3301.livefilestore.com/y2mk9ZIl0yV4bht3HluPKCNHFszFHqPUDv-ClEdOZwBdNIABbH7PD4Qm5G1SOtTlxDiUaWx5UalfORbqwufjJItmgurcyBeh5fdmXp3IU1Oo2RiRZz8K8D4oiAZxqLNA5Of/image005.png?psid=1)

上图点“确定”， 会弹出如下图：

![](https://msafyw.bl3301.livefilestore.com/y2mIIXqEHMo9Y8PvRumIPqKXvoRIyqF96RbGVN8wz6DwAgrhIyt_qMRR9jo0eGcT-SCj460_pS2tLJpdWfVxT8VApkbqWDlq84fByjF9R0Oek7dZB7ISLIKTENuyaYjtC0F/image007.png?psid=1)

上图这一步是询问你想要获取多少个可用的ip，默认是100个，点“确定”，然后软件就开始测试可用的通道，当软件窗口右上方的数值达到100时就是找到了100个可用的通道，如下图，斜杠右边的应该是是100，有时会多几个。.

![](https://msafyw.bl3301.livefilestore.com/y2mORrV5l-rZIZ9ugIKHlmXDZQWcNrsaTZxa4NVOIF4CB6pCH5BqdJKH6H_BmTUQxEKrYoCzvErC5NzNJl9TwDDum4c92qStTDhMq0LDBEHiWNBNXxjfs5N45heUE6ZCioW/image009.png?psid=1)

找到100个可用的ip可能需要几分钟或者更长时间，取决于你那里的网络封锁情况，还和你的系统是否修改过TCP/IP的并发连接数有关。
找到可用的ip后，左键点一下下图箭头所指的那个位置，也就是将搜到的ip排序，让ping值最小的排在最上面，（注意那个小三角的尖向上就是ping值小的排在最上面。图中的0107表示此ip的ping值是107毫秒，这个是比较快的了，用这个ip通道在4兆的带宽下看1080p视频是不卡的。）

![](https://msafyw.bl3301.livefilestore.com/y2mt1etYVXkS6ZSIOQ5mH0oVbO676D5jQ8Y-R-sM0jVZ5v0YsMvKzgxZp0vgSWighVocHjm8Lofn0Nx4FciYIVQgGuXCLVEE4oiWv2BIhgyexKIu9dKLnpdbS0la8ZetNWX/image011.gif?psid=1)

然后将第一页ping值最小的这些ip选中（选中的方法就是在软件窗口内白色区域按住鼠标左键划一下，选中第一页这些就可以），再将鼠标移到选中部分按右键，弹出的右键菜单选择“应用”＝》“选中的IP到用户配置文件”，左键点击下图白箭头所指“选中的IP到用户配置文件”：

![](https://msafyw.bl3301.livefilestore.com/y2mBt_WQeRdCGnsEIjSsHj2O0C0-vsPSmcbbIZGd-UTVOWMkE-fT9ou3drIEB4kJ-rpE4XNK0uGp3-WvtLJyUdiu4IWH79kT-TvScEK7Rl_r3vclJWn8lh2PN9KcXXOF8m8/image012.png?psid=1)

成功后会弹出提示，如下图：

![](https://msafyw.bl3301.livefilestore.com/y2mBPg2d9WoL0EGMefovH_dbmZwcTEh0QyqMmH62K9gfzE6U97IBeUrLMP4YWnihuumCEl_Pc4f0mAdTMG9WfgPWwGPgDgjTvj7HQVywvamfxQ/image014.png?psid=1)

点击“确定”，并关闭GoGo软件，再重新打开FFgo.exe就可以翻出去了。
**注：**如果GoGo窗口无法关闭，那就运行Agent文件夹内的“强退GoGo进程.bat”那个批处理。

**（二）特别需要注意的几个方面**
1）XP系统用户，如果检测ip的速度很慢，几分钟也找不到一个可用ip，那么你可以尝试修改系统的TCP/IP并发连接数，方法和详情请看我这篇日志：
https://github.com/comeforu2012/FQ_FAQ/wiki/3%E3%80%81TCPIP%E8%BF%9E%E6%8E%A5%E6%95%B0%E4%BF%AE%E6%94%B9

2）测试过程中，如果已经找到几十个可用的ip，那么可以点“停止测试”，然后应用这些已经找到的ip到配置文件。软件默认一次最多搜到100个可用ip，你可以修改这个数值，数值越大，检测需要的时间越长，不过找到的ip越多，里面速度快的也就越多，但是不要选择过多的ip应用到配置文件中，因为GoAgent配置文件中加入过多的ip效果并不好。

3）当你找到了一些可以用的ip后，不要再对已经找到的ip进行重复测试，切记！也就是说，找到可用的ip后，不要再点软件上方的那个“开始标准测试”的按钮，这样可能会造成已经得到的ip被防火墙屏蔽。

4）如果你有自己的ip数据库，可以导入软件中进行测试。
   方法：先将ip数据复制到剪贴板（也就是复制一下），然后鼠标右键点击GoGo软件窗口内，弹出菜单选择“应用”＝》“剪贴板中存在的IP”，左键点击如下图箭头所指：

![](https://msafyw.bl3301.livefilestore.com/y2mIZlFpf0A_sPRz72EgMiIflq5dAwD9Kw4hQPuy5DaaGeN-4jU_QxhPi5mBcQc69yohh9gHvByiAQs0awo7hfeCeOH6zVDAph0BIbzOtxCL6URq25GPjcQVqolG5-yJSSw/image016.png?psid=1)

导入成功后，窗口内就会出现导入的数据。然后点击“开始标准测试）就可以开始测试了。
