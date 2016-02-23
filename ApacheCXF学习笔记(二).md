## CXF架构
![CXF组件](attachment/img/2/components.png)

- Bus: 起到服务总线的作用.对应的spring配置文件为cxf.xml. 其核心类为org.apache.cxf.bus.CXFBusImpl, 其起到对endpoint拦截器的作用. 可可以通过SpringBusFactory.createBus()方法自定义cxf.xml文件
- 
- frontend 模型: 这是标准JAX-WS的编程模型. 另外, CXF还提供了simple frontend,不需要使用annotation方式来生产和消费服务
- 
- messaging和interceptors: CXF内部提供了一个拦截器链
![CXF拦截器](attachment/img/2/interceptor.png)
相同功能的拦截器可被进行分组到同一个phase中 

- service model: 比如对于WSDL的服务模型, 其结构为:
![CXF服务模型](attachment/img/2/service-model.png)

- data binding: Java和XML相互转换的数据绑定. CXF支持两种形式的方式: JAXB 和Aegis, 默认为JAXB

- protocol binding: 比如SOAP1.1, SOAP1.2, CORBA等. 对于WSDL中的binding标签 

- transport: 比如HTTP, CORBA, JMS等. 对于WSDL中的port标签
