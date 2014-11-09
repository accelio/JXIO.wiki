## JxioConnection
[JxioConnection](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/jxioConnection/JxioConnection.java) class provides RDMA end-point connectivity implemented on top of JXIO/AccelIO.
An application developer can use the InputStream and OutputStream impl provided by the JxioConnection classes to achieve RDMA send and receive from Java.


## JxioConnectionServer
[JxioConnectionServer](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/jxioConnection/JxioConnectionServer.java) is the server side RDMA implementation, listening for incoming JXIO/AccelIO connections. It is implemented to mimic the NETTY web server, where it creates a new thread to handle each new incoming connection data flow.


## The Protocol
* [[JxioConnection Protocol Explained]]