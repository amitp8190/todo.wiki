OkHttp VS HTTP/2
1.OkHttp is an efficient HTTP & HTTP/2 client for Android and Java applications.
2.It comes with advanced features such as connection pooling (if HTTP/2 isn’t available), transparent GZIP compression, and response caching to avoid the network completely for repeated requests.
3.It’s also able to recover from common connection problems and, on a connection failure, if a service has multiple IP addresses, 4.it can retry the request to alternate addresses.
5.At a high level, the client is designed for both blocking synchronous and nonblocking asynchronous calls.
6.OkHttp supports Android 2.3 and above. For Java, the minimum requirement is 1.7.
7.Okio is a modern,fast and efficient http client which supports http/2 and SPDY sits on top of Okio.
8.OKIO:a library that complements java.io and java.nio to make it much easier to access, store, and processes your data. It provides fast I/O and resizable buffers.


It is important to realize that since Retrofit 2.0:

Retrofit depends on OkHttp, which depends on Okio. Using Retrofit 2.0 means you are using OkHttp and Okio.
Gson is not bundled anymore with Retrofit. Retrofit can only deserialize (out of the box) HTTP bodies into OkHttp’s ResponseBody type.
There are several converters that can be added to Retrofit to support different types as XML or JSON.


