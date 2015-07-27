JXIO is a transaction Request-Response model.  
It is not a replacement for TCP which is a bi-direction stream.  
The client can sends a request which the server can answer with a response once it is ready.  

Below is a high level explanation of the control and data flows:  

1. [Running Context](https://github.com/accelio/JXIO/wiki/Control-and-Data-Flows-Explained#running-context)  
2. [Control flow](https://github.com/accelio/JXIO/wiki/Control-and-Data-Flows-Explained#control-flow)  
  * [Prepare the Server](https://github.com/accelio/JXIO/wiki/Control-and-Data-Flows-Explained#prepare-the-server)  
  * [Initiate a New Session](https://github.com/accelio/JXIO/wiki/Control-and-Data-Flows-Explained#initiate-a-new-session)  
  * [Closing an Active Session](https://github.com/accelio/JXIO/wiki/Control-and-Data-Flows-Explained#closing-an-active-session)  
  * [Server Shutdown](https://github.com/accelio/JXIO/wiki/Control-and-Data-Flows-Explained#server-shutdown)  
3. [Data flow](https://github.com/accelio/JXIO/wiki/Control-and-Data-Flows-Explained#data-flow)  

## Running Context
All progress in JXIO/Accelio is based on the application threads.
An [EventQueueHandler](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/EventQueueHandler.java#L88) (a.k.a.'EQH') object represents the JXIO/AccelIO context. 
The application must create one EQH for every thread it wants to use a JXIO object for send or receive of data. To get the JXIO engine working, the application thread should be calling [runEventLoop()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/EventQueueHandler.java#L88) in a blocking or partial blocking manner (with max event or time duration). 

#### Close Context
Close EventQueueHandler by calling EventQueueHandler.close(). This method is synchronous and it will wait until all objects listening on EventQueueHandler will close (ClientSession, ServerSession and ServerPortal). 

## Control flow
#### Prepare the Server
The [ServerPortal](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerPortal.java#L123) object is the listening port for new incoming connections.  
Additional [ServerPortal](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerPortal.java#L168) worker thread objects can be used to separate the worker threads from the main listener/balancer thread. Each worker thread require to use a ServerPortal with different port.  

#### Initiate a New Session
The [ClientSession](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ClientSession.java#L113) object initiates a connection to the main ServerPortal.   
A ServerPortal [ServerPortal:Callbacks:onNewSession()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerPortal.java#L80) event is called and the application needs to decided if to handle this new session on this main thread and call [ServerPortal:accept()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerPortal.java#L80) or move this new session to one of the worker threads for handling and call [ServerPortal:forward()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerPortal.java#L80).  
[ClientSession:Callbacks:onSessionEstablished()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ClientSession.java#L75) is called once session establishment is complete.  

#### Closing an Active Session
Each side can close an active session by calling [ClientSession:close()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ClientSession.java#L203) and/or [ServerSession:close()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerSession.java#L128).  
Once the [SESSION_CLOSED](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/EventName.java#L35) event is receive the connection between the client and server is no longer active. All resource must be returned back to the JXIO objects in order to fully free release these objects and the underlings resources (native mapped DirectByteBuffers).  

#### Server Shutdown
Shutdown server by calling [ServerPortal:close()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerPortal.java#L191).  


## MsgPool and Msg
Both ClientSession and ServerSession use [Msg](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/Msg.java)'s from the [MsgPool](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/MsgPool.java) in order to send and/or receive data.  
The MsgPool object is a native allocated buffer which is mapped to Java as a DirectByteBuffer. This buffer is RDMA capable and allows true zero copy from Java application to the wire and back to the application.  
JXIO maps the Java data transfers commands to RDMA READ/WRITE operations when message size is larger than 512 bytes. Else it will use RDMA SEND/RECV operations.

## Data flow
A JXIO ClientSession will call [sendRequest()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ClientSession.java#L166) to initiate a new request to the server. The JXIO ServerSession will receive the new request via the [onRequest()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerSession.java#L66) callback and should answer via [sendResponse()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ServerSession.java#L160) to the client any time it is ready to do so. The transaction is completed when the ClientSession receives the [onResponse()](https://github.com/accelio/JXIO/blob/master/src/java/org/accelio/jxio/ClientSession.java#L66) callback.

Multiple requests can be issued in parallel to utilize the max transaction rate and high bandwidth the JXIO/AccelIO framework provide applications.
Multiple ClientSession can be managed in parallel as well to manage different session and reach even high performance.