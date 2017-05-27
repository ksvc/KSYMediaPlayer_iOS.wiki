截取当前时刻播放的视频图像
      
### 一、方法 
[- (UIImage *)thumbnailImageAtCurrentTime](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/thumbnailImageAtCurrentTime)

### 二、说明

* 该方法获取到的图像为当前时刻显示在UIView上的图像，用户无需考虑内容自带的rotate信息；如果播放时有调用旋转/镜像方法，那么获取到的图像也是旋转/镜像的

### 三、示例代码  
```
[_player thumbnailImageAtCurrentTime];
```