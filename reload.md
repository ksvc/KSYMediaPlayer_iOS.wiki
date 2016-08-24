#### 描述
reload功能可以实现在不销毁播放器的情况下，重新启动拉流。需要注意的是播放内部不会主动调用该方法，建议在发生如下场景时调用该方法：  
* 当播放器调用方发现卡顿时，可以主动调用
* 当估计出更优质的拉流ip时，可以主动调用
* 当发生WiFi/3G网络切换时，可以主动调用
* 快速切换播放内容时，可以主动调用
* 接收到[MPMoviePlayerSuggestReloadNotification](消息通知)消息时，可以主动调用 
      
#### 方法
* [- (void)reload:(NSURL *)aUrl](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/reload:)  

* [- (void)reload:(NSURL *)aUrl flush:(bool)flush](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/reload:flush:)
  
* [- (void)reload:(NSURL *)aUrl flush:(bool)flush mode:(MPMovieReloadMode)mode](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/reload:flush:mode:)

#### 注意事项
该方法通常用于直播场景，点播播放建议使用[点播续播](点播续播)来完成重新加载的功能，直接使用该方法会从头开始播放
 
#### 示例代码
```
if (_player) {
   [_player reload:_reloadUrl flush:FALSE];
}
```