HTTP服务类使用说明
============================
###一、类说明
####1.HTTP服务类
#####1.1类路径
```java
org.voovan.http.server.HttpServer
```
#####1.2类方法说明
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

####2.HTTP服务配置类
#####2.1类路径
```java
org.voovan.http.server.WebServerConfig
```
是一个java bean类.
具体的 bean 属性有:

  |  包名                      | 名称           |
  | -------------             |:-------------: |
  | host                      | 服务器服务地址   |
  | port                      | 服务器服务端口   |
  | timeout                   | 连接超时时间(ms),默认30000 |
  | contextPath               | 上下文路径,默认静态文件加载路径 |
  | characterSet              | 默认字符集,默认 UTF-8 |
  | sessionContainer          | Session 容器类,默认java.util.Hashtable |
  | sessionTimeout            | Session 超时时间(m),默认30分钟 |
  | keepAliveTimeout          | KeepAlive 超时时间(m),默认5分钟 |

####3.HTTP服务实现类
#####3.1类路径
```java
org.voovan.http.server.HttpBizHandler
```

####4.WebSocket服务实现类
#####4.1类路径
```java
org.voovan.http.server.websocket.WebSocketBizHandler
```

