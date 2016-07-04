## 如何使用动态库?
### 下载framework

|名称|下载路径|库size| ipa size|  iOS要求|
| :---: | :---:|:---:|:---:|:---:|
|直播SDK静态库| framework/live/KSYMediaPlayer.framework|57M|2.9M| 7.0及以上|
|直播SDK动态库| framework/live/KSYMediaPlayerDy.framework|40M|3.5M| 8.0及以上|

### 优缺点
* 静态库体积更小，直播SDK对ipa的影响只有2.9M
* 静态库iOS版本要求更低，只需要iOS 7.0。
* 动态库能解决ffmpeg冲突问题。
* 静态库有依赖库，而动态库没有。静态库依赖以下第三方库：
  * libz.tbd
  * libstdc++.6.tbd