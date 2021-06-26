Catalina可以划分为两个模块：连接器（connector）和容器（container）。他们直接是多对一的关系。连接器负责将一个请求与容器相关联。它的工作包括为它接收到的每个http请求创建一个request对象和一个response对象。然后，它将处理过程交给容器。容器从连接器中接收到request对象和response对象，并负责调用相应的servlet的service()方法。



oracle密码

Ninigo#@#901