### 画面填充模式  
 
#### 描述
视频画面的填充模式，如无缩放，同比适配，满屏填充等效果
     
#### 声明
```
typedef NS_ENUM(NSInteger, MPMovieScalingMode) {
    MPMovieScalingModeNone,  
    MPMovieScalingModeAspectFit,  
    MPMovieScalingModeAspectFill,  
    MPMovieScalingModeFill  
};
```

#### 变量 
* MPMovieScalingModeNone — 无缩放  
* MPMovieScalingModeAspectFit — 同比适配，某个方向会有黑边  
* MPMovieScalingModeAspectFill — 同比填充，某个方向的显示内容可能被裁剪  
* MPMovieScalingModeFill — 满屏填充，与原始视频比例不一致

#### 说明
通过[scalingMode](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/scalingMode)属性来设置／获取当前所放模式，播放前或者播放中设置均生效。

#### 示例代码 
```
_player.scalingMode = MPMovieScalingModeAspectFit;
```