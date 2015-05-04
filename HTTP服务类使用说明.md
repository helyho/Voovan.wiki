HTTP服务类使用说明
============================
###一、类说明
####1.架构图
![架构图](http://d.hiphotos.baidu.com/shitu/pic/item/eaf81a4c510fd9f99437662b202dd42a2834a44b.jpg)
####2.HTTP服务类
#####2.1类路径
```java
org.voovan.http.server.HttpServer
```
#####2.2类方法说明
- 构造函数
```java
public HttpServer(WebServerConfig config) throws IOException
```
- 构造HTTP服务对象
- ***config:*** HTTP服务类的配置对象。

- HTTP 方法响应函数
```java
public void [Method](String routeRegexPath, HttpBizHandler handler) 
```
- 为 HTTP 方法提供服务,其中 Method 为HTTP（GET、POST等）方法。
- ***routeRegexPath:*** 服务路径正则匹配,不需要正则的^和$,系统会自动处理。
- ***handler:*** HttpBizHandler对象的实例用来支持具体的HTTP事件。

- 自定义 HTTP 方法响应函数
```java
public void otherMethod(String method, String routeRegexPath, HttpBizHandler handler) 
```
- 为 HTTP 方法提供服务,其中 Method 为HTTP（GET、POST等）方法。
- ***method:*** 自定义的 HTTP 方法,可以不用符合 HTTP 规范,注意已经实现的HTTP方法响应不会再被这个方法响应。
- ***routeRegexPath:*** 服务路径正则匹配,不需要正则的^和$,系统会自动处理。
- ***handler:*** HttpBizHandler对象的实例用来支持具体的HTTP事件。

- WebSocket响应函数
```java
public void socket(String routeRegexPath, WebSocketBizHandler handler)
```
- 为WebSocket方法提供服务。
- ***routeRegexPath:*** 服务路径正则匹配,不需要正则的^和$,系统会自动处理。
- ***handler:*** WebSocketBizHandler对象的实例用来支持具体的WebSocket事件。

####3.HTTP服务配置类
#####3.1类路径
```java
org.voovan.http.server.WebServerConfig
```
#####3.2属性说明
HTTP服务配置类是一个Java BEAN.
具体的 bean 属性有:

|  属性                      | 说明           |  BEAN函数      |
| :-----------------------  |:------------- |:----------|
|host                       |服务器服务地址   |public String getHost()<br>public void setHost(String host)|
|port                       |服务器服务端口   |public int getPort()<br>public void setPort(int host)|
|timeout                    |连接超时时间(ms),默认30000 |public int getTimeout()<br>public void setTimeout(int host)|
|contextPath                |上下文路径,默认静态文件加载路径 |public String getContextPath()<br>public void setContextPath(String host)|
|characterSet               |默认字符集,默认 UTF-8 |public String getCharacterSet()<br>public void setCharacterSet(String host)|
|sessionContainer           |Session 容器类,默认java.util.Hashtable |public String getSessionContainer()<br>public void setSessionContainer(String host)|
|sessionTimeout             |Session 超时时间(m),默认30分钟 |public int getSessionTimeout()<br>public void setSessionTimeout(int host)|
|keepAliveTimeout           |KeepAlive 超时时间(m),默认5分钟 |public int getKeepAliveTimeout()<br>public void setKeepAliveTimeout(int host)|

####4.HTTP服务实现接口
#####4.1接口路径
```java
org.voovan.http.server.HttpBizHandler
```
#####4.2函数说明
```java
public void Process(HttpRequest request,HttpResponse response) throws Exception
```
- 业务请求会调用用户实现的这个类
- ***request:*** HTTPServer 请求对象,对应的类`org.voovan.http.server.HttpRequest`。
- ***response:*** HTTPServer 响应对象,对应的类`org.voovan.http.server.HttpResponse`。

####5.WebSocket服务实现接口
#####5.1接口路径
```java
org.voovan.http.server.websocket.WebSocketBizHandler
```

#####5.2函数说明
```java
public void onOpen(HttpRequest upgradeRequest);
```
- WebSocket连接事件响应函数
- ***params:*** WebSocket 连接时的 HTTP 请求中的参数.

```java
public ByteBuffer onRecived(HttpRequest upgradeRequest,ByteBuffer message);
```
- WebSocket接收消息事件响应函数
- ***params:*** WebSocket 连接时的 HTTP 请求中的参数.
- ***message:*** WebSocket 接收的消息缓冲字节.

```java
public void onClose();
```
- WebSocket关闭事件响应函数

###二、HTTP Server使用举例
```java
//构造 HttpServer 对象
HttpServer httpServer = HttpServer.newInstance();
			
//普通 GET 请求样例
httpServer.get("/", (req, resp) -> {
    //读取并再日志记录 Session 信息用于测试 Session 可用性。
	if (req.getSession() != null && req.getSession().getAttributes("Time") != null) {
		Logger.simple("Session saved time is: " + req.getSession().getAttributes("Time"));
	}
    //设置 Session
	req.getSession().setAttribute("Time", TDateTime.now());
    //输出
    resp.write(fileContent);
    resp.write("{"
          + "\"Method\":\"PathGET\","
          + "\"name\":\""+req.getParameter("name")+"\","
          + "\"age\":\""+req.getParameter("age")+"\""
       + "}");
});

//带路径参数的 GET 请求样例
httpServer.get("/:name/:age", (req, resp) -> {
    //读取并再日志记录 Session 信息用于测试 Session 可用性。
    if (req.getSession() != null && req.getSession().getAttributes("Time") != null) {
      Logger.simple("Session saved time is: " + req.getSession().getAttributes("Time"));
    }
    //设置 Session
    req.getSession().setAttribute("Time", TDateTime.now());
    resp.write(fileContent);
    resp.write("{"
          + "\"Method\":\"PathGET\","
          + "\"name\":\""+req.getParameter("name")+"\","
          + "\"age\":\""+req.getParameter("age")+"\""
       + "}");
});


// 重定向 请求样例
httpServer.get("/redirect", (req, resp) -> {
	resp.redirct("http://www.baidu.com");
});

//POST 请求样例
httpServer.post("/", (req, resp) -> {
    //读取并再日志记录 Session 信息用于测试 Session 可用性。
    if (req.getSession() != null && req.getSession().getAttributes("Time") != null) {
      Logger.simple("Session saved time is: " + req.getSession().getAttributes("Time"));
    }
    //设置 Session
    req.getSession().setAttribute("Time", TDateTime.now());
    String contentType = req.header().get("Content-Type").split(";")[0];
    resp.write("{"
      		+ "\"Method\":\"PathGET\","
      		+ "\"name\":\""+req.getParameter("name")+"\","
      		+ "\"age\":\""+req.getParameter("age")+"\""
       + "}");
});

//WebSocket请求样例
httpServer.socket("/websocket", new WebSocketBizHandler() {
	
	@Override
	public ByteBuffer onRecived(HttpRequest upgradeRequest, ByteBuffer message) {
		Logger.info(new String(message.array()));
		String msg = "This is server message. Client message: \r\n\t\""+new String(message.array())+"\"";
		return ByteBuffer.wrap(msg.getBytes());
	}
	
	@Override
	public void onOpen(HttpRequest upgradeRequest) {
		Logger.info("WebSocket connect!");
	}
	
	@Override
	public void onClose() {
		Logger.info("WebSocket close!");
		
	}
});

//HttpServer服务启动
httpServer.Serve();
```