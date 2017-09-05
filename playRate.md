## 倍速播放

播放SDK提供正向倍速播放的功能，可自由选择播放的速度，如快速播放、慢速播放、正常倍速播放。

> v2.5.0及以上版本支持该功能

### 1. 定义

[@property (nonatomic) float playbackSpeed](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/audioDataBlock)

### 2. 说明
* 取值范围为0.5-2.0，其中播放速度在[0.5, 1.0)区间内为慢速播放，等于1.0时为正常速度播放，在（1.0, 2.0]区间内为快速播放
* 目前只支持正向的倍速播放，不支持逆向的倍速播放（即后退播放）
* 播放前及播放过程中设置均有效果
* 非正常倍速播放时，[videoDataBlock](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/videoDataBlock)及[audioDataBlock](http://ksvc.github.io/KSYLive_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/audioDataBlock)里面上抛的数据时间戳依然为原始时间戳

### 3. 调用示例
```
   _player.playbackSpeed = 2.0;
```
