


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
