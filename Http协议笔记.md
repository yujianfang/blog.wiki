## http协议 ##
### 1.报文格式 ###
请求报文格式
```
方法 URI     协议版本
GET /xxx/xxx HTTP/1.1   

//请求首部
HOST: xxx.xxx.xxx  
Connection:keep-alive
Content-Type:application/x-www-form-urlencoded
Content-Lenght:1=16

//内容实体
name=mike&age=22
```
返回报文格式
```
协议版本  状态码  状态码原因短语
HTTP/1.1 200 ok

Date:Tue, 10 Jul 2012 06:50:15 GMT
Content-Length:263
Content-Type:text/html

<html>
...
```
http是无状态的
### 2.Http方法
1.GET:获取资源  
2.POST:传输实体主体  
3.PUT:传输文件(HTTP/1.1的PUT 方法自身不带验证机制,故一般不采用此方法)  
4.HEAD:获得报文首部 (与GET一致,只是不返回报文主题部分)  
5.DELETE:删除文件(与PUT相反的方法,但是同样不带验证机制,故一般不采用DELETE方法)  
6.OPTIONS:询问支持的方法  
7.TRACEL:追踪路径  
8.CONNECTL:要求用隧道协议连接代理  
使用格式如下: CONNECT 代理服务期名:端口号 HTTP版本  
### 3.http中的http信息
http报文  
请求报文与响应报文    
请求行:包含请求的方法,请求的URI和Http版本   
状态行:包含响应结果码,原因短语和Http版本  
首部字段:一般有四种:通用首部、请求首部、响应首部和实体首部  
其他 可能包含Cookie等  


发送多种数据的多部分对象集合
multipart/form-data
在Web表单上传时使用
multipart/byteranges
状态码206(partial Content,部分内容) 相应报文包含了多个范围内容时使用(不太懂,没大用过,先标记)