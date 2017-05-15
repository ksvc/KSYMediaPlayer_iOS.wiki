## 播放跳转seek
[金山云播放SDK][ksymediaplayer]默认支持cache内seek。

比如当前播放时刻为100秒，已经cache了100秒。那么seek点在100至200秒内时，将直接从cache内读取，这样提高了数据利用率。

### 概述
播放点播文件时可以通过以下方式调整播放进度和位置。当前提供两种seek方式：
* 普通seek，在指定seek点前寻找关键帧。seek位置和起播位置会有误差，误差最大在一个gop。
* 精准seek，拖动到哪就从哪开播，但是seek过程略耗时，没有普通seek反应快
      
### 1. 普通seek
与MPMoviePlayerController相同的属性
[@property (nonatomic) NSTimeInterval currentPlaybackTime](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Protocols/KSYMediaPlayback.html#//api/name/currentPlaybackTime)
  
#### 1.1 示例代码  
```
if (_player) {
     _player.currentPlaybackTime = 200;        //播放进度跳转到200s处
}
```

### 2. 精确定位
[– seekTo:accurate:](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/seekTo:accurate:)  

因为currentPlaybackTime属性进行跳转定位时依赖的是视频关键帧，当文件总时长较小或视频关键帧间隔较大时，无法做到精确定位，所以v1.9.1版本SDK中新增一个跳转函数。
* accurate设置为YES时为精确定位  
* accurate设置为NO时功能等同于[currentPlaybackTime](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Protocols/KSYMediaPlayback.html#//api/name/currentPlaybackTime)  

#### 2.1 示例代码  
```
if (_player) {
     [_player seekTo:10 accurate:YES];		//播放进度跳转到10s处
}
```


[ksymediaplayer]:https://github.com/ksvc/KSYMediaPlayer_iOS