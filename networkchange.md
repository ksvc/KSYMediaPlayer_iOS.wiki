### 网络变化时的处理  

在实际播放过程中，用户设备网络会不可避免的发生变化，通常的变化类型分为以下几种:   
 1. wifi A切换到wifi B
 2. wifi切换到3G/4G 
 3. 3G/4G切换到wifi，且关闭3G/4G
 4. 3G/4G切换到wifi，未关闭3G/4G 
 5. 短时间断网后又重连上

* 在1、2、3这三种情况下，由于网络发生了变换，播放SDK内部拉流使用的原有连接失效，此时画面停止，如果不及时通知播放器采取重连机制，则播放SDK会一直等待读超时(具体时间可通过[setTimeout](http://ksvc.github.io/KSYMediaPlayer_iOS/html/Classes/KSYMoviePlayerController.html#//api/name/setTimeout:readTimeout:)配置)后上报播放结束。建议APP检测到网络发生以上情况时，调用[reload](reload)方法，触发播放器立刻进行重连，提升用户体验

* 第4种情况，开始播放时使用的是3G/4G，打开wifi后，由于没有关闭3G/4G，此时播放正常，也就是在这种情况下，播放SDK依然使用的是3G/4G的网络。如果APP不希望用户由此产生高额的流量费用，建议及时调用[reload](reload)方法

* 第5种情况，如果断网时间小于读超时时间，播放器会自动恢复播放；如果断网时间大于读超时时间，播放器会在超时结束后上报播放结束消息
