## 探测网络连通性

### 一、功能描述
* Ping方式：相当于执行ping命令
   - 功能：检查端到端的连通性，查看对端的响应时间（包括最短，最长，平均）及丢包率
   - 优缺点：探测过程快，结果简明易懂，但是无法知道链路上各节点状况
   - 适用场景：在不关心链路上各节点信息，只希望判断对端可用性的情况下推荐该方式

* MTR方式：相当于执行MTR命令
   - 功能：查看链路上各节点的ip地址、响应时间（包括最短，最长，平均）及丢包率
   - 优缺点：能够得知链路上各节点状况，判断问题所在，但探测过程需要时间，结果相对复杂，需要相关人员具备基本的网络知识
   - 适用场景：在关注链路整体状态，希望定位问题节点的情况下推荐该方式

### 二、功能实现
* 相关功能均有由类KSYNetTracker实现
* v1.9.5及以上

### 三、配置项

| 属性/方法 | 默认值 | 说明 | 有效范围 |
|:-------:|:-----:|:----:|:----:| 
|action|KSY_NETTRACKER_ ACTION_MTR|探测方式: Ping 或者 MTR|KSY_NETTRACKER_ ACTION_MTR - KSY_NETTRACKER_ ACTION_PING |
|timeout|1000|探测报文的超时时间，单位是ms|100 - 2000 |
|maxttl|64|探测使用的最大ttl值|1 - 0x7FFFFFFF |
|number|10|探测次数| 1 - 20 |

### 四、消息通知

#### 1. KSYNetTrackerOnceDoneNotification
  * 完成一次探测时发送一次通知

#### 2. KSYNetTrackerFinishedNotification
  * 完成一次探测时发送一次通知

#### 3. KSYNetTrackerErrorNotification
  * 完成一次探测时发送一次通知

### 五、调用示例

#### 1. 创建探测对象KSYNetTracker

```
    tracker =  [[KSYNetTracker alloc] init];
```

#### 2. 配置属性

```
    tracker.action = KSY_NETTRACKER_ACTION_MTR;
```

#### 3. 开始探测

```
    [tracker start:@"www.baidu.com"];
```

#### 4. 获取探测结果

```
    tracker.routerInfo[0];
```

### 六、补充说明