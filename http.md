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

