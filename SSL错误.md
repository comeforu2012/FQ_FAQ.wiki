如果你的系统是Win7及以上系统，一般来说，右键点击Chrome+.exe，然后再点“以管理员身份运行”，这样操作一次就不会出现下面的情况。你可以先试试，还是不行再往下看。

***

当你使用我分享的的**[谷歌浏览器](https://github.com/comeforu2012/truth/wiki/ChromePlus)**遇到访问YouTube、Facebook、Twitter、Google等以https开头的网址时出现【SSL错误】，https那里有个斜杠，如下图：

![](https://l1gipa.bl3301.livefilestore.com/y2m-EnWrneG7IeXK-xn1NTr6j---1VnLuK6vvmOY22gyklvuvslN4KEBL5P5stqBFVRu4Ep2NfCKWiluZ_LlEdOQjsHfzGEmThpoJw71O1CLhb7i3CngAREUBDi48I58BtE/psb%20%280%29.png?psid=1)

或者提示【该网站的安全证书不受信任！】、或者页面排版混乱，这种情况都是GoAgent的证书没有成功导入造成的，需要自己手动导入一次证书。导入方法如下：
 在Agent文件夹内有一个名为CA.crt的文件，如果你电脑隐藏了文件的扩展名，那么它的名字就是CA，它就是证书文件，如下图：

![](https://l1gipa.bl3301.livefilestore.com/y2mWSc-tFY_RnVAy_KR62iq8F9k22MuvNK727EUbF3rTYwLDyqc51mYCZb4k38Mk6B9LomIyYcQjxxKlvHmUZeRDj7LX5bUBWgcBvMRGbKcFKT3K_Uvw4ziaPPPPkWJ90cQ/psb%20%281%29.png?psid=1)

双击这个CA.crt文件，弹出的小窗口点【安装证书】，如下图：

![](https://l1gipa.bl3301.livefilestore.com/y2mLWWMpmt1nWS8q83bhbQv4TQtAzDK2yRHcCCFUzHBwmu8hzEys7SQexCjLfOIBFf07NWsAKWyO0tNLYKCCbUcgQcs1ygpAlsVEcvJdVFjE47-8Ar3EEOqI7Stlglt38-h/psb%20%282%29.png?psid=1)

弹出窗口点【下一步】，如下图

![](https://l1gipa.bl3301.livefilestore.com/y2m8glroj17BfIBeF96qrSpNRimmmpDmI-a2OSi-xk9mDiRPywc1i4nMVkwyudUvMaPHMSpU5bZbXC1IEDn645V41_IuoZjE-w3_YiBrDlEzEivkrvaYn32njthjjFCcZ_U/psb%20%283%29.png?psid=1)

下图中，点选【将所有证书放入下列存储区】，然后点【浏览】

![](https://l1gipa.bl3301.livefilestore.com/y2maZ_bNl3-P1VRCpowIsclWOENngnAWZdzbhicu1dRgdfl5JcIdB45XPqTQOOAZ35874pN6arfWFkT4fYmLYJl4q9Cozv9JIfzcOF2jYeKnUsAK3BeqNzpqIgjX53ehY1d/psb%20%284%29.png?psid=1)

弹出的小窗口内点选【受信任的根证书颁发机构】，然后【确定】，再点【下一步】，如下图：

![](https://l1gipa.bl3301.livefilestore.com/y2mCqhsPHzHmQ4DhUdtp0Bb1AG2mFRY5KQDMXyA_OfGaGjgn_h7r582Und9HrgeRMw2UXu3TZYcDT4Qbh17kW4eIUaqzgjKXygHxl2zbe_Vi4q1AVoUe_uDZqhNnSKd9hF6/psb%20%285%29.png?psid=1)

接下来点【完成】，如下图：

![](https://l1gipa.bl3301.livefilestore.com/y2m5oNPuevgL9teR3zPeBxQ-DQN_wh-Ayicc-ngYc04RpIxWsMPKaMyyMrR4zCpGWkETmBnvlAGJyM0nX-ef5zkfdV4ztSKzwTGK2wE-9eU7_YHk--nj-wISWjgWs-n8CQQ/psb%20%286%29.png?psid=1)

在弹出的窗口点【是】。如下图〔如果没出现下图这个安全警告，说明系统已经存在此证书〕

![](https://l1gipa.bl3301.livefilestore.com/y2mwtkpvukLdknhXrjN8nKAbe10PNHgmmTC8yev6YGWe1MpU39NTKayTxg0kw5RxzsZgnNwXNI5QMMxy6_4naa9cLavyrfIoxXW0A-maPQosfCSITRcxKWjY2pFGxiPz0x6/psb%20%287%29.png?psid=1)

![](https://l1gipa.bl3301.livefilestore.com/y2mWkV2faS0fcAJXKDJskAN3eUV68JDbI_olzDO7vURA__i1pOW0_cez_0DFfkxXybDHBkZAOcp_FPPYgBbPCbn0qVkqCPdlO4P1qqCQr0OCE6CKcWe9z1QvH_DvyTLdwID/psb%20%288%29.png?psid=1)

提示导入成功，点【确定】，最后关闭那个证书窗口就可以了。 

**说明：**如果相比**[火狐](https://github.com/comeforu2012/truth/wiki/FirefoxPlus)**来说你更喜欢用[谷歌浏览器](https://github.com/comeforu2012/truth/wiki/ChromePlus)，那么导入证书这个操作就是必须掌握的技术，整个过程比较简单，用不了一分钟。只需要导入一次，除非是重装了系统或者从证书管理器里删除了证书，否则不需要再次导入。

> 其实GoAgent软件本身具备自动导入证书的功能，在第一次启动软件的时候就执行自动导入证书到系统中，但是由于每个电脑内的环境不一样，个别安全类软件一干扰，就会造成证书不能成功导入，直接影响https开头的网站。
     

**注：** **[火狐](https://github.com/comeforu2012/truth/wiki/FirefoxPlus)**内置证书管理器，那个我已经导入了证书，所以火狐一般不会出现这个问题。除了火狐，其它浏览器都是使用系统的证书管理器，所以才会出现这样的问题，但也不是每台电脑都会出现。
