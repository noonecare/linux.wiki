MIME type 不同，浏览器对于接受到的 response 采取的操作不同。比如如果 response 的 Content-Type 为 text/*, 那么浏览器会直接打开 response， 把 response 的内容显示在窗口中。如果 response 的 Content-Type 为 application/*, 那么浏览器一般会把 response 保存到本地。除此之外，不同浏览器对于相同 MIME type 的 response 采取的操作也可能不一样。 




Restful architecture

Principal:
- Uniform interface
- Client/Server separation
- Stateless
> - session state is always hold on the client side
- Cacheable
> - response can be set cacheable or not 
- Layered
> - load balance

Strength
> - Simplicity
> - Agility


- http 就是 restful , restful 就是 http

不是这样的，http 是传输协议，restful 是构建系统的架构。常用的 http api 是依据 RESTFUL 架构设计的，但是 http 可以不按照 RestFul 设计 API。同理 RestFul 也可以用其他的传输协议（比如 ftp）来实现。


- http response code, 总体上讲 2XX 是 OK, 3XX 是跳转， 4XX 是客户端错误， 5XX 是服务器端错误。下面我列出常用返回码：

|status code|reason phrase|meaning|
|---|---|---|
|200|ok||
|201|created||
|202|Accepted||
|203|Non-Authoritative||
|204|No Content||
|205|Reset Content||
|206|Partial Content||
|300|See Other||
|304|Not Modified||
|305|Use Proxy||
|306|(Unused)||
|307|Temporary Redirect||
|400|Bad Request||
|401|Unauthorized||
|402|Payment Required||
|403|Forbidden||
|404|Not Found||
|405|Method Not Allowed||
|406|Not Acceptable||
|407|Proxy Authentication Required||
|408|Request Timeout||
|409|Conflict||
|410|Gone||
|411|Length Required||
|412|Precondition Failed||
|413|Request Entity Too Large||
|414|Request URI Too Long||
|415|Unsupported Media Type||
|416|Requested Range Not Satisfiable||
|417|Expectation Failed||
|500|Internal Server Error||
|501|Not Implementation||
|502|Bad Gateway||
|503|Service Unavailable||
|504|Gateway Timeout||
|505|HTTP Version Not Supported||

我的体会是，应该不需要记这么多的 Response Code, 会被考到的 Response Code 机会都是对应 HTTP 中重要方面知识的 response code。我被考到过 ： 302 是跳转， 304 是关于 cache 的，表示资源没有被修改过。401 是关于安全认证的，表示请求没有被 authorized。

- http 中 session 和 cookie 的区别（这是一道面试题，我当时回到这道题说 session 就是会从 response 中取出 cookies 添加到 request 中的机制，其实session 很好理解，只是如果被面试官提问时，有点懵，因为感觉这个问题挺无聊的）。
> - Session是在服务端保存的一个数据结构，用来跟踪用户的状态，这个数据可以保存在集群、数据库、文件中；
> - Cookie是客户端保存用户信息的一种机制，用来记录用户的一些信息，也是实现Session的一种方式。


- 认证与安全
