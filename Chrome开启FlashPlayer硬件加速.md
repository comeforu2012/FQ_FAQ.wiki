本文转载自[Freedom 博客](http://www.faith.ga/)。原文地址：http://www.faith.ga/3087.html
***
Chrome本身内嵌了个FlashPlayer播放器，但此FlashPlayer在播放Youtube视频时默认没开启GPU硬件加速功能，解码和渲染都靠CPU来计算，也就是俗称的『软解』。如果使用的机器比较老旧的话，长时间播放高清视频，CPU会基本处于满载状态，导致温度过高，风扇加大转速，进而产生较大噪音。

解决的方法就是让Chrome使用非内嵌FlashPlayer，从而正常开启『硬解』。去**[Adobe官网](d/)**下载个NPAPI版本FlashPlayer安装即可。下载前记得去掉右面杀毒软件的勾选，否则会默认安装个杀毒软件。
