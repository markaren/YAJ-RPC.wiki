Welcome to the YAJ-RPC wiki!

YAY-RPC is a [JSON-RPC 2.0](http://www.jsonrpc.org/specification) implementation written in Kotlin.

Services are defined as regular methods as shown below.

```java
@RpcMethod
public String greet(String name) {...}
```
For a more elaborate example see [RpcServices] (https://github.com/markaren/YAJ-RPC/wiki/RpcServices)

For your convenience, it comes bundled with ready to use server and clients for: 

* [WebSockets](https://github.com/markaren/YAJ-RPC/wiki/WebSockets)
* [TPC/IP](https://github.com/markaren/YAJ-RPC/wiki/TCP-IP)
* [HTTP](https://github.com/markaren/YAJ-RPC/wiki/HTTP)
* [ZMQ](https://github.com/markaren/YAJ-RPC/wiki/ZMQ)

Enjoy!
