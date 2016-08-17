### 使用一个实例进行多次播放

#### 描述
支持使用一个实例进行多次播放，不需要在每次播放都创建新的播放器实例

#### 使用方法

#### 说明
* 
* 


#### 示例代码
```
//首次播放，创建播放器实例
NSURL *url = [NSURL URLWithString:@"http://maichang.kssws.ks-cdn.com/upload20150716161913.mp4"];
KSYMoviePlayerController *player = [[KSYMoviePlayerController alloc] initWithContentURL: url];
player.shouldAutoplay = TRUE;
[player prepareToPlay];

//使用一个实例再次播放
[player reset];
url = [NSURL URLWithString:@"rtmp://live.hkstv.hk.lxdns.com/live/hks"];
[player setUrl:url];
[player prepareToPlay];

//销毁播放器实例
[player stop];
player = nil;
```