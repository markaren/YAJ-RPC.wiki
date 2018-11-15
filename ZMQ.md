
YAJ-RPC includes both a server and client implementations for ZMQ, using the REP/REQ socket pattern. As async messaging cannot be performed with this pair, only synchronous messaging is available. 


```java

import info.laht.yaj_rpc.net.AbstractRpcClient;
import info.laht.yaj_rpc.net.RpcServer;
import info.laht.yaj_rpc.net.zmq.RpcZmqClient;
import info.laht.yaj_rpc.net.zmq.RpcZmqServer;

import java.io.IOException;
import java.util.Scanner;

public class ZmqTest {

    public static void main(String[] args) throws IOException {

        RpcHandler handler = new RpcHandler(new SampleService());

        int port = 9997;
        RpcServer server = new RpcZmqServer(handler);
        server.start(port);

        AbstractRpcClient client = new RpcZmqClient("localhost", port);

        client.notify("SampleService.returnNothing", RpcParams.noParams());

        RpcParams params = RpcParams.listParams("Clint Eastwood");
        RpcResponse response = client.write("SampleService.greet", params).get();
        String result = response.getResult(String.class); 
        System.out.println("Response=" + result); //prints 'Hello Client Eastwood!'

        client.close();
        server.close();
    }

}

```