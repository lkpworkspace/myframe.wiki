# worker中的实现
- Init: 发送kWaitForMsg给主框架
- Run: 使用poll监听cmd_channel中fd的消息和其它外部的fd
- Run: 使用DispatchMsg分发消息
- Run：接收到kRunWithMsg，发送kWaitForMsg消息继续监听主框架发来的消息

## Q1 主框架同时回复kRun和kRunWithMsg
- 不会收到kRun消息，因为我们直接使用DispatchMsg进行发送和接收，不会被poll捕捉到