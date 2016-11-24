#### 描述
播放点播文件时可以通过以下方式调整播放进度  
      
##### 与MPMoviePlayerController相同的属性
[@property (nonatomic) NSTimeInterval currentPlaybackTime](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Protocols/KSYMediaPlayback.html#//api/name/currentPlaybackTime)
  
##### 示例代码  
```
if (_player) {
     _player.currentPlaybackTime = 200;        //播放进度跳转到200s处
}
```

##### 精确定位
[– seekTo:accurate:](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/seekTo:accurate:)  

因为currentPlaybackTime属性进行跳转定位时依赖的是视频关键帧，当文件总时长较小或视频关键帧间隔较大时，无法做到精确定位，所以v1.9.1版本SDK中新增一个跳转函数  
accurate设置为YES时为精确定位  
accurate设置为NO时功能等同于[currentPlaybackTime](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Protocols/KSYMediaPlayback.html#//api/name/currentPlaybackTime)  

##### 示例代码  
```
if (_player) {
     [_player seekTo:10 accurate:YES];		//播放进度跳转到10s处
}
```