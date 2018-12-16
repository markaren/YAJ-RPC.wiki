YAJ-RPC comes bundled with a HTTP server and client.

```java
import info.laht.yaj_rpc.net.AbstractRpcClient;
import info.laht.yaj_rpc.net.RpcServer;
import info.laht.yaj_rpc.net.http.RpcHttpClient;
import info.laht.yaj_rpc.net.http.RpcHttpServer;

public class HttpDemo {

    public static void main(String[] args) throws Exception {

        RpcHandler handler = new RpcHandler(new SampleService());

        int port = 9997;
        RpcServer server = new RpcHttpServer(handler);
        server.start(port);

        AbstractRpcClient client = new RpcHttpClient("localhost", port);
        // or
        // AbstractRpcClient client = new RpcOkHttpClient("localhost", port);
        RpcParams params = RpcParams.listParams("Clint Eastwood");

        RpcResponse response = client.write("SampleService.greet", params).get();
        String result = response.getResult(String.class); 
        System.out.println(result); //prints 'Hello Client Eastwood!'

        client.close();
        server.close();

    }

}
```

### Implementing you own client

In order for your client to work with the server, you must:

* Set Content-Type to application/json-rpc
* Use POST
* Put payload data in the request body

This is how the provided client has been implemented in kotlin: 

```kotlin
val con = (URL(url).openConnection() as HttpURLConnection).apply {
    setRequestProperty("Content-Type", "application/json-rpc")
    requestMethod = "POST"
    doOutput = true
    outputStream.use {
        it.write(msg.toByteArray(Charset.forName("UTF-8")))
        it.flush()
    }
    connect()
}
```