YAY-RPC supports TCP/IP, and comes bundles with both server and client. The client can handle both asynchronous and synchronous calls. 

```java

import info.laht.yaj_rpc.net.AbstractAsyncRpcClient;
import info.laht.yaj_rpc.net.RpcServer;
import info.laht.yaj_rpc.net.tcp.RpcTcpClient;
import info.laht.yaj_rpc.net.tcp.RpcTcpServer;
import kotlin.Unit;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

public class TcpDemo {

    public static void main(String[] args) throws Exception {

        RpcHandler handler = new RpcHandler(new SampleService());

        int port = 9997;
        RpcServer server = new RpcTcpServer(handler);
        server.start(port);

        AbstractAsyncRpcClient client = new RpcTcpClient("localhost", port);

        RpcParams params = RpcParams.listParams("Clint Eastwood");

        RpcResponse response = client.write("SampleService.greet", params);
        String result = response.getResult(String.class); //prints 'Hello Client Eastwood!'
        System.out.println(result);

        CountDownLatch latch = new CountDownLatch(1);
        client.writeAsync("SampleService.greet", params, res -> {
            System.out.println(res.getResult(String.class)); //prints 'Hello Client Eastwood!'
            latch.countDown();
            return Unit.INSTANCE;
        });
        latch.await(1000, TimeUnit.MILLISECONDS); //wait a little bit for the async operation to return

        client.close();
        server.close();

    }

}

```

### WARNING

If you are implementing your TCP/IP client in another language, you MUST add a 4 byte header to you message that encodes the length of the trailing message.

Similarly, when parsing incoming messages, you must first decode the first 4 bytes of the message. This represents the length of the remainder of the received transmission. 