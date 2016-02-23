## JAX-WS Front-end

### Code-First
- WebService注解
![WebService注解](attachment/img/3/webservice-annotation.png)

- SoapBinding注解
![SoapBinding注解](attachment/img/3/soapbinding-annotation.png)

- WebMethod注解
![WebMethod注解](attachment/img/3/webmethod-annotation.png)

### Contract-First
wsdl标签和Java 组件对应关系:
![WSDL和Java对应](attachment/img/3/wsdl-java.png)

wsdl2java命令说明:
![wsdl2java命令说明](attachment/img/3/wsdl2java.png)

## dynamic client
使用JaxWsDynamicClientFactory实现

## Dispatch和Provider
传统的webservice调用会进行xml/对象之间的转换, 这对于有些比较大的xml(对象)来说相互转换会比较耗时. 这时候就可以考虑使用dispatch/provider方式, 他们操作的是原生的xml.client端dispatch xml消息, server端provider 服务

对于dispatch/provider来说, 消息(*message*)有两种模型: Message和Payload. Message包含SOAP Header和Body, 而Payload只包含SOAPBody

dispatch/provider会用到三个消息对象:
- javax.xml.transform.Source: 对应XML Document. 具体实现有DOMSource, SAXSource和StreamSource
- javax.xml.soap.SOAPMessage: 如果传输采用SOAP协议,则此对应SDOAP消息, 包含SOAPPart(Header+Body)和AttachmentPart. 此时消息模型必须为Message
- javax.activation.DataSource: 对应MIME类型的集合数据

## Web Service Context
web服务client server交互会有上下文(*context*)信息, 这些信息被存放在javax.xml.ws.handler.MessageContext之中.这些上下文信息根据范围不同,又可分为:
- application: 应用级. 对handler, client 和service endpoint均可见
- handler: 只对handler可见

##Simple Front-End
![frontend和simplefrontend比较](attachment/img/3/jaxwsfrontend-simplefrontend-compare.png)