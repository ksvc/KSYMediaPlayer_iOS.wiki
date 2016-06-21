## DEBUG信息说明

* **获取版本号**

&#160; &#160; &#160; &#160;调用播放器方法[getVersion](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/getVersion)获得当前的版本信息

* **获取服务器地址**

&#160; &#160; &#160; &#160;调用播放器属性[serverAddress](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/serverAddress)获取播放文件所在的服务器地址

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

&#160; &#160; &#160; &#160;播放出首个视频画面时，会发送MPMoviePlayerFirstVideoFrameRenderedNotification通知，用监听到该消息时的时间减去调用prepareToPlay方法时的时间，得到的差值即为首个视频帧的出现时间

* **获取首个音频帧的出现时间**

&#160; &#160; &#160; &#160;播放出首个音频帧时，会发送MPMoviePlayerFirstAudioFrameRenderedNotification通知，，用监听到该消息时的时间减去调用prepareToPlay方法时的时间，得到的差值即为首个音频帧的出现时间

* **获取播放时间**

&#160; &#160; &#160; &#160;调用播放器属性[currentPlaybackTime](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Protocols/KSYMediaPlayback.html#//api/name/currentPlaybackTime)
获取当前播放时间

* **获取可播放长度**

&#160; &#160; &#160; &#160;调用播放器属性[playableDuration](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/playableDuration)
获取当前播放文件的总时长

* **获取节目总时长**

&#160; &#160; &#160; &#160;调用播放器属性[duration](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/duration)
获取当前播放文件的总时长

* **获取卡顿次数**

&#160; &#160; &#160; &#160;调用播放器属性[bufferEmptyCount](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/bufferEmptyCount)
获取从开始到现在缓冲的次数

* **获取卡顿总时长**

&#160; &#160; &#160; &#160;调用播放器属性[bufferEmptyDuration](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/bufferEmptyDuration)获取从开始到现在每次缓冲的时间和

* **获取最大缓冲时长**

&#160; &#160; &#160; &#160;调用播放器属性[bufferTimeMax](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/bufferTimeMax)
获取允许的最大缓冲时长

* **获取当前的下载速率**

&#160; &#160; &#160; &#160;播放器中没有直接提供获取当前下载速率的方法，但是提供了获取当前下载数据大小的属性[readSize](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/readSize)（单位是Byte），通过前后两次获取该属性值，用两次的差值处以时间差，即可以得到当前的下载速率

* **获取QOS信息**

&#160; &#160; &#160; &#160;调用播放器属性[qosInfo](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/qosInfo)即可获得播放的Qos信息，其中的具体含义可以查看[KSYQosInfo](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYQosInfo.html)
