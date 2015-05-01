HTTP客户端类使用指南
========================

###一、类说明
####类路径：
```java
org.voovan.http.client.HttpClient
```

####方法说明:
#####1.构造函数
```java
public HttpClient(String urlString)
```
 - 构造一个 HttpClient 对象
 - ***urlString:***请求的 URL 地址

#####2.HTTP方法设置
```java
public void setMethod(String method)
```
 - 为当前 HTTP 设置请求方法,如:GET、POST、HEAD、CONNECT、TRACE、DELETE等
 - ***method:***方法字符串

#####3.HTTP方法设置
```java
public Header getHeader()
```
 - 获取HTTP 请求头

#####4.HTTP请求参数
```java
public HttpClient putParameters(String name,Object value)
```
 - 为HTTP设置请求参数，这里设置的参数会根据 GET/POST 等请求的规范自动附加到请求中。
 - ***name:***参数名
 - ***value:***参数值

#####5.HTTP multipart请求
```java
public void addPart(Part part)
```
 - 类似Form 的 Actiong="POST" enctype="multipart/form-data"提交的请求
 - ***part:***`org.voovan.http.message.packet`对象封装了HTTP multipart请求