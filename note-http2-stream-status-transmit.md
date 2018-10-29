HTTP/2的流(Stream)是有状态的。当客户端或服务器端在使用某个流去发送或接收特定帧(Frame)或包含特定标签(Flag)的帧时，会引起流的状态的转化。HTTP/2协议定义的流状态，如下所示：

![http31](/uploads/deb28bcfa3ca183fa2c778a407f24467/http31.png)

总的说，HTTP/2为流的整个生命周期定义了7种状态：IDLE，RESERVED(LOCAL)，RESERVED(REMOTE)，OPEN，HALF CLOSED(LOCAL)，HALF CLOSED(REMOTE)和CLOSED。当一端发送或接收头部块(由一个HEADERS/PUSH_PROMISE帧和紧随它的零到多个CONTINUATION帧组成的集合)或RST_STREAM帧，或包含有END_STREAM标签的帧(HEADERS和DATA)之后，将改变流的状态。

流的状态基于各端自己的视角。由于帧的传输会有网络延迟，在同一时刻，不同端认为的流的状态可能是不同的。比如，当发送端使用一个处于IDLE状态的流发送一个不包含END_STREAM标签的HEADERS帧之后会立即认为该流处于OPEN状态，但此时接收端尚未得到该HEADERS帧，所以在那一时刻，接收端依然认为该流的状态是IDLE。

> IDLE，所有流的开始状态值
>> * 发送/接收HEADERS帧，进入open状态
>> * PUSH_PROMISE帧只能在已有流上发送，导致创建的本地推送流处于"RESERVED(LOCAL)"状态
>> * 在已有流上接收PUSH_PORMISE帧，导致本地预留一个流处于"RESERVED(REMOTE)"状态
>> * HEADERS/PUSH_PROMISE帧以及后面的零个或多个CONTINUATION帧，只要携带有END_STREAM标志位，流状态将进入"HALF CLOSED"状态
>> * 只能接收HEADERS和PRIORITY，否则报PROTOCOL_ERROR类型连接错误


> RESERVED，为推送保留一个流稍后使用
>> * RESERVED (LOCAL)，服务器端发送完PUSH_PROMISE帧本地预留的一个用于推送流所处于的状态
>>> * 只能发送HEADERS、RST_STREAM、PRIORITY帧
>>> * 只能接收RST_STREAM、PRIORITY、WINDOW_UPDATE帧

>> * RESERVED (REMOTE)，客户端接收到PUSH_PROMISE帧，本地预留的一个用于接收推送流所处于的状态
>>> * 只能发送WINDOW_UPDATE、RST_STREAM、PRIORITY帧
>>> * 只能接收RST_STREAM、PRIORITY、HEADERS帧

>> * 不满足条件，需要报PROTOCOL_ERROR类型连接错误

> OPEN，用于两端发送帧，需要发送数据的对等端需要遵守流量控制的通告。
>> * 每一端可以发送包含END_STREAM标志位的帧，导致流进入"HALF CLOSED"状态
>> *每一端都可以发送RST_STREAM帧，流进入"CLOSED"状态


> HALF CLOSED
>> * HALF CLOSED(LOCAL)，发送包含有END_STREAM标志位帧的一端，流进入本地半关闭状态
>>> * 不能发送WINDOW_UPDATE，PRIORITY和RST_STREAM帧
>>> * 可以接收到任何类型帧
>>> * 接收者可以忽略WINDOW_UPDATE帧，后续可能会马上接收到包含有END_STREAM标志位帧
>>> * 接收到优先级PRIORITY帧，可用来变更依赖流的优先级顺序，有些小复杂了
>>> * 一旦接收到包含END_STREAM标志位的帧，将进入"CLOSED"状态

>> * HALF CLOSED(REMOTE)，接收到包含有END_STREAM标志位帧的一端，流进入远程半关闭状态
>>> * 对流量控制窗口可不用维护
>>> * 只能接收RST_STREAM、PRIORITY、WINDOW_UPDATE帧，否则报STREAM_CLOSED流错误
>>> * 终端可以发送任何类型帧，但需要遵守对端的当前流的流量控制限制
>>> * 一旦发送包含END_STREAM标志位的帧，将进入"CLOSED"状态
>>> * 一旦接收或发送RST_STREAM帧，流将进入"CLOSED"状态。

> CLOSED，流的最终关闭状态
>> * 只允许发送PRIORITY帧，对依赖关闭的流进行重排序
>> * 终端接收RST_STREAM帧之后，只能接收PRIORITY帧，否则报STREAM_CLOSED流错误
>> * 接收的DATA/HEADERS帧包含有END_STREAM标志位，在一个很短的周期内可以接收WINDOW_UPDATE或RST_STREAM帧；超时后需要作为错误对待
>> * 终端必须忽略WINDOW_UPDATE或RST_STREAM帧
>> * 终端发送RST_STREAM帧之后，必须忽略任何接收到的帧
>> * 在RST_STREAM帧被发送之后收到的流量受限DATA帧，转向流量控制窗口连接处理。尽管这些帧可以被忽略，因为他们是在发送端接收到RST_STREAM之前发送的，但发送端会认为这些帧与流量控制窗口不符。
>> * 终端在发送RST_STREAM之后接收PUSH_PROMISE帧，尽管相关流已被重置，但推送帧也能使流变成“保留”状态。因此，可用RST_STREAM帧关闭一个不想要的承诺流

另外，补充要求：
- 针对具体状态中出现没有允许出现的帧，需要作为协议错误(PROTOCOL_ERROR)类型的连接错误处理
- 在流的任何状态下，PRIORITY帧都可以被发送或接收
- 未知帧可以被忽略

---

_这里再附上流的其他属性_

**流的并发数量**
- 每一端都可以发送包含有SETTINGS_MAX_CONCURRENT_STREAMS参数的SETTINGS帧限制对等端流的最大并发量
- 对等端接收之后遵守终端最大并发量限制约定
- 状态为"open"或"half closed"的流需要计入限制总数
- 保留态"reserved"流不算入限制总数内
- 终端接收到HEADERS帧导致创建的流总数超过限制，需要响应PROTOCOL_ERROR或REFUSED_STREAM错误，具体哪一种错误，需要根据终端是否可以检测得到允许自动重复重试
- 终端想降低SETTINGS_MAX_CONCURRENT_STREAMS设置的活动流的上限，若低于当前已经打开流的数值，可以选择光比溢出的流或者允许流继续存在直到完成

**流的优先级**

流的优先级在于允许终端向对端表达所期待的给予具体流更多资源支持的意见的表达，不能保证对端一定会遵守，非强制性需求建议；默认值16。在资源有限时，可以保证基本数据的传输。优先级改变：
- 终端可在新建的流所传递HEADERS帧中包含优先级priority属性
- 可单独通过PRIORITY帧专门设置流的优先级属性

**流依赖**

- 流与流之间存在依赖、被依赖关系。所有流默认依赖流0x0；推送流依赖于传输PUSH_PROMISE的关联流。
- 依赖权重值1~256区间，对于依赖同一父级的子节点，应该根据权重比列进行分配资源。
- 对于依赖同一个父级流的子节点被指定相关权重值，以及可用资源的分配比重。子节点之间顺序不固定。

![选区_011](/uploads/4b2ace42dc711436c39a43581d80ad98/选区_011.png)

- 一旦设置独家专属标志（exclusive flag）将为现有依赖插入一个水平的依赖关系，其父级流只能被插入的新流所依赖。比如流D设置专属标志并依赖于流A：

![选区_012](/uploads/d87922db9b712659abe9c87b1955eaa2/选区_012.png)

- 流的依赖树形模型，底层的流只能等到上层流被关闭或无法正常运转/失效时，才会被分配到资源
- 流无法依赖自身，否则为PROTOCOL_ERROR流错误
- 在流依赖树形模型中，父节点优先级，以及专属依赖流的加入等，都会导致已有优先级重排序

![选区_013](/uploads/015833d9fffad87249330882bef0cbb1/选区_013.png)

