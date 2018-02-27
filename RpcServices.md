
RPC methods are regular methods annotated with @RpcMethod, like so:

```java
import info.laht.yaj_rpc.RpcMethod;
import info.laht.yaj_rpc.AbstractRpcService;

class MyService implements RpcService {

    @Override
    public String getName() {
        return "MyService";
    }

    @RpcMethod
    public String greet(String input)  {
        return "Hello " + input + '!';
    }

    @RpcMethod
    public ComplexType handleComplexType(ComplexType complex)  {
        ... //do something to compex
        return complex;
    }

    static class ComplexType {
        ... //fields and stuff
    }

}
```

Complex types can be an argument as well as the return type. It will work as long as [Gson](https://github.com/google/gson) can handle the serialization/deserialization process. You can help it by supplying your own TpyeAdapters.
