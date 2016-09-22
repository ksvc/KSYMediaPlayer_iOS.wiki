### 静音
#### 描述
* 设置播放过程中有无声音输出
* 在[prepareToPlay](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Protocols/KSYMediaPlayback.html#//api/name/prepareToPlay)前设置或者播放过程中动态调整均有效  

#### 方法
[@property (nonatomic) BOOL shouldMute](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/shouldMute)  

#### 示例代码
```
_player.shouldMute = YES;
```

### 画面隐藏
#### 描述
* 设置播放过程中有无画面输出
* 设置该属性为YES后，底层不再进行视频的渲染动作
* 在[prepareToPlay](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Protocols/KSYMediaPlayback.html#//api/name/prepareToPlay)前设置或者播放过程中动态调整均有效

#### 方法
[@property (nonatomic) BOOL shouldHideVideo](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/shouldHideVideo)

#### 示例代码
```
_player.shouldHideVideo = YES;
```