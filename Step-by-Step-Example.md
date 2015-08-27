
####Provision Tree
Provisioning the tree means create the root of resource tree in the Iotdm server.This operation needs admin access permission. So it is only accessed through Restconf.  
```java
public void provisionTree(){
    Http http=new Http();
    http.start();
    http.restConf(
         RestconfApi.URL,
         RestconfApi.PAYLOAD,
         RestconfApi.USERNAME,
         RestconfApi.PASSWORD
    );
    http.stop();
}
```
This example use default setting for provisioning that create root resource named as InCSE1. The type of root is CSEBase.  
![](https://github.com/wucangji/iotdm-client-master/blob/master/Figure1.png)
   
####Create AE under root
```java
public void createAE(){
        //AE Resource to be created
        AE ae=new AE();
        ae.setAppID("5678");
        ae.setAppName("1234");
        ae.setOntologyRef("iphone");
        //Request carrying AE to be created.
        RequestPrimitive requestPrimitive=new RequestPrimitive();
        requestPrimitive.setFrom("local");
        //Set Destination from root of Resource for creation
        requestPrimitive.setTo("InCSE1");
        //Resource Name of resource to be created
        requestPrimitive.setName("AE");
        //Set OneM2m Operation
        requestPrimitive.setOperation(OneM2M.Operation.CREATE.value());
        requestPrimitive.setRequestIdentifier("12345");
        //Set ResourceType to be created
        requestPrimitive.setResourceType(OneM2M.ResourceType.AE.value());
        requestPrimitive.setPrimitiveContent(new PrimitiveContent());
        //Request carry resource content
        requestPrimitive.getPrimitiveContent().getAny().add(ae);

        //Exchange carry the content of request and destination of request
        Exchange exchange=new Exchange();
        exchange.setHost("localhost");
        exchange.setPort("8282");
        exchange.setRequestPrimitive(requestPrimitive);

        //Initialization of Http client responsible for transmission.
        Http http=new Http();
        http.start();
        http.send(exchange);
        http.stop();
    }
```

![](https://github.com/wucangji/iotdm-client-master/blob/master/Figure2.png)

![](https://github.com/wucangji/iotdm-client-master/blob/master/Figure6.png)

![](https://github.com/wucangji/iotdm-client-master/blob/master/Figure7.png)

####Update AE
```java
public void update(){
        //AE Resource to be updated
        AE ae=new AE();

        //Updated Attribute
        ae.setOntologyRef("ipad");

        //Request carrying AE to be updated.
        RequestPrimitive requestPrimitive=new RequestPrimitive();
        requestPrimitive.setFrom("local");
        //Set path of resource to be updated
        requestPrimitive.setTo("InCSE1/AE1");
        //Set OneM2m Operation
        requestPrimitive.setOperation(OneM2M.Operation.UPDATE.value());
        requestPrimitive.setRequestIdentifier("12345");
        requestPrimitive.setPrimitiveContent(new PrimitiveContent());
        //Request carry resource content
        requestPrimitive.getPrimitiveContent().getAny().add(ae);

        //Exchange carry the updated content of request and destination of request
        Exchange exchange=new Exchange();
        exchange.setHost("localhost");
        exchange.setPort("8282");
        exchange.setRequestPrimitive(requestPrimitive);

        //Initialization of Http client responsible for transmission.
        Http http=new Http();
        http.start();
        http.send(exchange);
        http.stop();
        System.out.println(exchange.toString());
    }
```
![](https://github.com/wucangji/iotdm-client-master/blob/master/Figure3.png)

####Retrieve AE 
```java
    public void retrieve(){
        //Request
        RequestPrimitive requestPrimitive=new RequestPrimitive();
        requestPrimitive.setRequestIdentifier("12345");
        requestPrimitive.setFrom("local");
        //Set the path of resource to be retrieved
        requestPrimitive.setTo("InCSE1/AE1");
        //Set OneM2m Operation
        requestPrimitive.setOperation(OneM2M.Operation.RETRIEVE.value());
        
        //Exchange carry the content of request and destination of request
        Exchange exchange=new Exchange();
        exchange.setHost("localhost");
        exchange.setPort("8282");
        exchange.setRequestPrimitive(requestPrimitive);

        //Initialization of Http client responsible for transmission.
        Http http=new Http();
        http.start();
        http.send(exchange);
        http.stop();
    }
```
![](https://github.com/wucangji/iotdm-client-master/blob/master/Figure2.png)
####Delete AE
```java
  public void delete(){
        //Request
        RequestPrimitive requestPrimitive=new RequestPrimitive();
        requestPrimitive.setFrom("local");
        requestPrimitive.setRequestIdentifier("12345");

        //Set the path of resource to be deleted
        requestPrimitive.setTo("InCSE1/AE1");
        requestPrimitive.setOperation(OneM2M.Operation.DELETE.value());

        //Exchange carry the content of request and destination of request
        Exchange exchange=new Exchange();
        exchange.setHost("localhost");
        exchange.setPort("8282");
        exchange.setRequestPrimitive(requestPrimitive);

        //Initialization of Http client responsible for transmission.
        Http http=new Http();
        http.start();
        http.send(exchange);
        http.stop();
        System.out.println(exchange.toString());
    }
```
![](https://github.com/wucangji/iotdm-client-master/blob/master/Figure4.png)