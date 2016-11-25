## CXF支持的传输协议
- SOAP Over HTTP: 
  SOAP目前有两个协议版本: v1.1和v1.2. 当使用SOAP v1.1版本时, soap:binding 标签的transport属性设置为 http://schemas.xmlsoap.org/soap/http . 当使用SOAP v1.2版本时,使用<soap12:binding>标签
- HTTP Only: 使用<http:binding>标签
- HTTP Conduit: 用于设置HTTP连接的一些属性. 一般用户客户端.使用方式如下:
	- 定义http-conf名词空间
	- 使用 http-conf:conduit 标签
	- 在 http-conf:conduit 标签内使用比如 http-conf:client 或 http-conf:tlsClientParameters之类的标签

  http-conf:client可用的属性见下:
![http-conf:client属性](attachment/img/4/httpconduit-httpconf-client.png)

- HTTP Destination: 用于server端的HTTP设置. 结合<http-conf:destination>和<http-conf:server>标签使用
  
  http-conf:server可用的属性见下:
![http-conf:server属性](attachment/img/4/httpdestination-httpconf-server.png)

- HTTPs: 使用HTTP Conduit可以很轻松的实现HTTPs传输. 当然, server服务器(比如Tomcat, Jetty,Resin等)也需要配置支持HTTPs

- JMS: 使用JMS可实现异步传输
![JMS传输](attachment/img/4/transport-jms.png)

- Local: 

	![Local传输](attachment/img/4/transport-local.png)

## 高级特性
### phase
phase指的是具有相同或相似功能的拦截器分类. chain由一系列拦截器组成. CXF中的chain分为:
- InBound Chain: 如下phase属于Inbound Chain
![InBound Chain的phase](attachment/img/4/inboundchain-phases.png)
- OutBound Chain
![OutBound Chain的phase](attachment/img/4/outboundchain-phases.png)
- Fault Chain

### feature
feature不同于interceptor, 它是对client, server, bus, 和interceptor提供额外的功能. 当前初始化时, 其initialize()方法会被调用

### invoker
invoker对service endpoint起作用. 可以将其理解成类似于AOP的作用