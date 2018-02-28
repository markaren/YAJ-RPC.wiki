For your convenience, YAJ-RPC comes bundled with both a server and client for WebSockets.
The client supports both asynchronous and synchronous rpc calls.


```java
import info.laht.yaj_rpc.net.AbstractAsyncRpcClient;
import info.laht.yaj_rpc.net.RpcServer;
import info.laht.yaj_rpc.net.ws.RpcWebSocketClient;
import info.laht.yaj_rpc.net.ws.RpcWebSocketServer;
import kotlin.Unit;

class WebSocketDemo {

    public static void main(String[] args) throws Exception {

        RpcHandler handler = new RpcHandler(new SampleService());

        int port = 9997;
        RpcServer server = new RpcWebSocketServer(handler);
        server.start(port);

        AbstractAsyncRpcClient client = new RpcWebSocketClient("localhost", port);

        RpcParams params = RpcParams.listParams("Clint Eastwood");
        RpcResponse response = client.write("SampleService.greet", params);
        String result = response.getResult(String.class); //prints 'Hello Client Eastwood!'
        System.out.println(result);

        client.writeAsync("SampleService.greet", params, res -> {
            System.out.println(res.getResult(String.class)); //prints 'Hello Client Eastwood!'
            return Unit.INSTANCE;
        });

        client.close();
        server.close();

    }

}
```