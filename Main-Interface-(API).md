###Restconf API
***Restconf interface*** aims to provide admin http access to Iotdm. So in this project, only Http implements Restconf API.
```java
public interface RestconfApi {
    ...
    public void restConf(String url,String payload,String username,String password);
}
```

###Client API
***Client interface*** is for implementation of OneM2M Client in different protocols(Http, Coap, Mqtt). 
```java
public interface ClientApi {
    public void start();
    public void stop();
    public void send(Exchange iotdmExchange);
}
```

Currently, an implementation of HTTP is provided. In future, Coap and Mqtt is comming soon.


***Exchange*** is content carrier for bidirectional communication, in which both RequestPrimitive and ResponsePrimitive are data model class,carrying request content and response content respectively.  

```java
public class Exchange {
    private RequestPrimitive requestPrimitive;
    private ResponsePrimitive responsePrimitive;
    private String host;
    private String port;
    private String timeout;
    private Client client;
    ...
}
```