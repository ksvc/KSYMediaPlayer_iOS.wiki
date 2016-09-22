#### 描述
播放时调节播放器的音量，不影响其它app和系统音量
      
#### 方法
[- (void)setVolume:(float)leftVolume rigthVolume:(float)rightVolume](https://ksvc.github.io/KSYMediaPlayer_iOS/doc/html/Classes/KSYMoviePlayerController.html#//api/name/setVolume:rigthVolume:)

#### 示例代码 
````
-(void)onLeftVolumeChanged:(UISlider *)slider
{
    if (_player){
        [_player setVolume:slider.value/100 rigthVolume:sliderRightVolume.value/100];
    }
}

-(void)onRightVolumeChanged:(UISlider *)slider
{
    if (_player){
        [_player setVolume:sliderLeftVolume.value/100 rigthVolume:slider.value/100];
    }
}
```