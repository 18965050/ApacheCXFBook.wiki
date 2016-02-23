## XML的组成部分
- namespace:使用xmlns来表示, 值为URI(*Uniform Resource Identifier*),作用和Java的package类似:避免元素和属性的冲突
- schema: 用于定义 XML文档 结构, 内容, 语义的一种手段 

## SOAP(Simple Object Access Protocol)
简单对象访问协议. 由可选的Header和一个Body组成

## WSDL(Web Services Description language)
Web服务描述语言. 定义了一系列endpoint用于信息交互.这些endpoint被称之为point. 
point有两部分组成:
- 抽象定义操作(类似于Java中的方法, 用portType标签表示)和消息(类似于方法的入参,出参. 用message标签表示)
- 具体定义操作使用的网络协议, 服务位置和消息格式.

## REST(Representational State Transfer)
表述性状态传递. 这个既不是一个技术,也不是一个标准,只是web资源暴露的指导原则. 

## 服务注册
服务注册提供了服务发现的机制. 这一般是由UDDI(Universal Description, Discovery and Integration)文件来实现. 但UDDI并不像WSDL一样被广泛采纳. 

## Web Service
- 定义:
> A Web service is a software system identified by a URI whose public interfaces and
bindings are defined and described using XML (specifically WSDL). Its definition
can be discovered by other software systems. These systems may then interact
with the web service in a manner prescribed by its definition, using XML-based
messages conveyed by Internet protocols. 


- 两种开发方式:SOAP 和 RESTful
- 组成:服务提供方, 服务消费方和可选的注册中心
![CXF架构](attachment/img/1/archetecture.png)

## SOAP格式
SOAP消息绑定有两种格式:Document 和 RPC(RPC方式不能校验数据有效性). 另外,消息传输也有两种方式: encoded和literal 

## Apache CXF
- 历史:　由Celtix和XFire组成. 其中, Celtix是一个ESB组件, XFire是一个SOAP框架

- Why CXF
	- 广泛的web服务标准支持, 包括: JAX-WS(包含JAXB和SAAJ), WSDL, JAX-RS等等
	- 支持POJO
	- frontend编程API
	- 丰富的工具支持. 包括Java2WSDL, WSDL2Java, WSDL2JavaScript,WSDL Validator等等
	- 支持RESTful服务
	- 支持不同的绑定方式: XML或JSON
	- 使用方便(与Spring完美结合), 部署简单(支持多种Web容器)