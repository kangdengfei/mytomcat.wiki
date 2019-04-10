## Filter使用
拦截器需继承AbstractLinkedProcessor类，同时重写doProcess()方法,方法里为这个过滤器实现的具体功能。
```
public class AuthProcessor extends  AbstractLinkedProcessor<FullHttpRequest,FullHttpResponse> {

    @Override
    public void doProcess(FullHttpRequest httpRequest,FullHttpResponse httpResponse) {
        System.out.println("auth: 认证通过");
    }
}
```

同时实现`Filter`接口并实现`doFilter`方法。项目启动时会自动扫描包中实现`Filter`接口的类，通过反射方式创建对象。具体使用方式如下：
```
public class LinkedProcessorChainFilter implements Filter<FullHttpRequest,FullHttpResponse,LinkedProcessorChain>  {

    @Override
    public void doFilter(FullHttpRequest httpRequest ,FullHttpResponse httpResponse,LinkedProcessorChain chain) {
        chain.addLast(new AuthProcessor());
        chain.process(httpRequest,httpResponse);
    }
}
```