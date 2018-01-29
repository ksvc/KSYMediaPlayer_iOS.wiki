## 主备URL
### 应用场景
iOS11以下的系统不支持H265视频的硬解，所以在iOS11以下系统播放H265视频时，播放器会自动选择使用软解播放，而软解H265会比较消耗cpu造成设备性能发热量大，性能不稳定。 这种情况下可以提供两个URL，一个为H265视频，一个为H264视频，由播放器来判断应该播放哪个视频

### 使用方式
KSYMoviePlayerControllerl类中新增初始化方法[– initWithContentURL:backupURL:](http://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/initWithContentURL:backupURL:)，使用两个URL进行初始化，两个URl分别为H265和H264格式视频

```
- (instancetype)initWithContentURL:(NSURL *)url backupURL:(NSURL*)backupURL;
```

其他功能用法与使用其他方式初始化没有区别