## 如何使用动态库?
### 下载framework
直播SDK位于framework/live/目录下

|名称|库名称|库size| ipa size|  iOS要求|
| :---: | :---:|:---:|:---:|:---:|
|直播SDK静态库| KSYMediaPlayer.framework|57M|2.9M| 7.0及以上|
|直播SDK动态库| KSYMediaPlayerDy.framework|40M|3.5M| 8.0及以上|

### 优缺点
* 静态库体积更小，直播SDK对ipa的影响只有2.9M
* 静态库iOS版本要求更低，只需要iOS 7.0。
* 动态库能解决ffmpeg冲突问题。
* 静态库有依赖库，而动态库没有。静态库依赖以下第三方库：
  * libz.tbd
  * libstdc++.6.tbd

### 注意事项
为了能够顺利提交app至app store, 需要移除动态库中的x86_64和i386平台，具体操作如下:

进入KSYMediaPlayerDy.framework目录，执行命令：
* lipo KSYMediaPlayerDy -remove x86_64  -output KSYMediaPlayerDy
* lipo KSYMediaPlayerDy -remove i386  -output KSYMediaPlayerDy

执行完成后可使用lipo -info KSYMediaPlayerDy命令确认当前的动态库已经移除上面两个平台

如果不执行上述操作，那么在提交app store的时候，可能会出现ITMS-90087, ITMS-90209, ITMS-90125错误。

