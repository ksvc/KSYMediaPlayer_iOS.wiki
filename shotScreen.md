## 截取当前时刻播放的视频图像
有两个组件提供了获取图像的接口：
* [KSYMoviePlayerController][KSYMoviePlayerController]
* [KSYMediaInfoProber][KSYMediaInfoProber]

### 1. 通过播放器获取
#### 1.1 方法 
[- (UIImage *)thumbnailImageAtCurrentTime](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/thumbnailImageAtCurrentTime)

#### 1.2 说明

* 该方法获取到的图像为当前时刻显示在UIView上的图像，用户无需考虑内容自带的rotate信息；如果播放时有调用旋转/镜像方法，那么获取到的图像也是旋转/镜像的

#### 1.3 示例代码  
```
[_player thumbnailImageAtCurrentTime];
```

### 2. 通过prober获取
#### 2.1 方法
```
- (UIImage *)[getVideoThumbnailImageAtTime][getVideoThumbnailImageAtTime]:(NSTimeInterval)seekTime width:(int)width height:(int)height

```
#### 2.2 使用
请见[prober wiki][prober wiki]

### 3. 差异
* [KSYMoviePlayerController][KSYMoviePlayerController]，只能在播放过程中调用，只能截取当前播放时刻的画面
* [KSYMediaInfoProber][KSYMediaInfoProber]，任意时刻都可以调用，截图的画面是设置时间附近关键帧画面


[KSYMediaInfoProber]:https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMediaInfoProber.html
[KSYMoviePlayerController]:https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html
[getVideoThumbnailImageAtTime]:https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMediaInfoProber.html#//api/name/getVideoThumbnailImageAtTime:width:height:
[prober wiki]:https://github.com/ksvc/KSYMediaPlayer_iOS/wiki/prober