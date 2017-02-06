### 视频反交错处理  

#### 描述
当播放视频为场编码时，在播放运动画面时会出现水平条纹现象，要避免这个问题需要对视频进行反交错处理
     
#### 声明
```
typedef NS_ENUM(NSUInteger, MPMovieVideoDeinterlaceMode) {
    ///关闭反交错
    MPMovieVideoDeinterlaceMode_None = 0,
    ///自动判断是否打开反交错
    MPMovieVideoDeinterlaceMode_Auto,
};

@property(nonatomic) MPMovieVideoDeinterlaceMode deinterlaceMode;
```

#### 说明
* 通过[deinterlaceMode](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/deinterlaceMode)属性来设置／获取当前配置
* 目前只有点播库支持该功能，直播库不支持

#### 示例代码 
```
_player.deinterlaceMode = MPMovieVideoDeinterlaceMode_Auto;
```