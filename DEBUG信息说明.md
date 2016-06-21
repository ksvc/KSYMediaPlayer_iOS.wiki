## DEBUG信息说明

* **获取版本号**

&#160; &#160; &#160; &#160;调用播放器方法[getVersion](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/getVersion)

* **获取服务器地址**

&#160; &#160; &#160; &#160;调用播放器方法[serverAddress](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/serverAddress)

* **获取http DNS解析时间**

&#160; &#160; &#160; &#160;调用播放器方法[getMetadata](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/getMetadata)
后，通过查询kKSYPLYHttpAnalyzeDns关键字获得DNS解析时间

&#160; &#160; &#160; &#160;_只对http协议播放有效，其它协议的播放获取到的值为NULL_

* **获取http服务器链接时间**

&#160; &#160; &#160; &#160;调用播放器方法[getMetadata](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/getMetadata)
后，通过查询kKSYPLYHttpConnectTime关键字获得服务器连接时间

&#160; &#160; &#160; &#160;_只对http协议播放有效，其它协议的播放获取到的值为NULL_

* **获取首个http包接收时间**

&#160; &#160; &#160; &#160;调用播放器方法[getMetadata](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/getMetadata)
后，通过查询kKSYPLYHttpFirstDataTime关键字获得客户端接收到的首个http数据包时间

&#160; &#160; &#160; &#160;_只对http协议播放有效，其它协议的播放获取到的值为NULL_

* **获取视频的宽高信息**

&#160; &#160; &#160; &#160;监听到MPMovieNaturalSizeAvailableNotification通知后，调用播放器属性[naturalSize](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/naturalSize)
查询视频的宽高信息

* **获取首个视频帧的出现时间**

* **获取首个音频帧的出现时间**

* **获取播放时间**

* **获取可播放长度**

* **获取节目总时长**

* **获取卡顿次数**

* **获取卡顿总时长**

* **获取最大缓冲时长**

* **获取当前的下载速率**

* **获取QOS信息**


