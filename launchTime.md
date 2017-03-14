### 开播时间

### 描述
直播时的开播时间是个比较重要的性能指标，在直播APP中一般指的是从点击直播房间，到出现直播画面开始播放的耗时  
这里提供如何计算及分析与播放SDK相关的开播时间

### 开播时间的计算
* 播放SDK提供了MPMoviePlayerFirstVideoFrameRenderedNotification和MPMoviePlayerFirstAudioFrameRenderedNotification两个通知，分别在播放器显示出第一帧画面和播放出第一帧声音时产生，计算首屏时间时需要注册这两个消息的监听，参见[notification](notification)  
* 在调用[prepareToPlay](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Protocols/KSYMediaPlayback.html#//api/name/prepareToPlay)之前进行一次计时
* 在监听到MPMoviePlayerFirstVideoFrameRenderedNotification消息之后再次计时
* 两次计时之差即为开播时间（或者说首屏时间）

### 耗时分析
* 播放SDK提供了[getMetadata](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/getMetadata)方法来获取网络相关的耗时，见[debug信息说明](debugInfo)中的说明
```
NSDictionary *meta = [_player getMetadata];
long dnsAnalyzetime = (long)[(NSNumber *)[meta objectForKey:kKSYPLYHttpAnalyzeDns] integerValue];//DNS解析用时，单位毫秒
long connectTime = (long)[(NSNumber *)[meta objectForKey:kKSYPLYHttpConnectTime] integerValue];//http连接耗时，单位毫秒
long firstDataTime = (long)[(NSNumber *)[meta objectForKey:kKSYPLYHttpFirstDataTime] integerValue];//http首包数据接收耗时，单位毫秒
```
* 该参数目前只对http协议生效
* 这三个参数为网络相关耗时，出现问题是可以通过调整网络解决
* 这三个参数相加的值会比之前计算的首屏时间稍小，剩余的时间为SDK内部解码渲染的耗时，相对来说耗时较短