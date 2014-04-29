A single threaded server and client example code.  
The client sends a single message to the server and exits after
receiving the response.  
Server waits for the next new client connection.

**"Hello World" on server side:**

    $ examples/runHelloWorld.sh server 56.10.10.13 6000
    LD library is: /.autodirect/mtrswgwork/alexr/development/jxio/examples
    Compiling JAVA files....
    Running Server side test...
    2014-04-29 09:58:50,795 main INFO  HelloServer:44 waiting for JXIO incoming connections
    2014-04-29 09:59:14,657 main INFO  HelloServer:90 [SUCCESS] Got event onSessionNew from 56.10.10.12, URI='rdma://56.10.10.13:6000/'
    2014-04-29 09:59:14,661 main INFO  HelloServer:108 [SUCCESS] Got a message request! Prepare the champagne!
    2014-04-29 09:59:14,662 main INFO  HelloServer:116 msg is: 'Hello Server'
    2014-04-29 09:59:14,667 main INFO  HelloServer:135 [EVENT] Got event SESSION_CLOSED


**"Hello World" on client side**

    $ examples/runHelloWorld.sh client 56.10.10.13 6000
    LD library is: /.autodirect/mtrswgwork/alexr/development/jxio/examples
    Compiling JAVA files....
    Running Client side test...
    2014-04-29 09:59:14,631 main INFO  HelloClient:68 Try to establish a new session to 'rdma://56.10.10.13:6000/'
    2014-04-29 09:59:14,661 main INFO  HelloClient:102 [SUCCESS] Session established! Hurray !
    2014-04-29 09:59:14,663 main INFO  HelloClient:106 [SUCCESS] Got a message! Bring the champagne!
    2014-04-29 09:59:14,664 main INFO  HelloClient:114 msg is: 'Hello to you too, Client'
    2014-04-29 09:59:14,665 main INFO  HelloClient:118 Closing the session...
    2014-04-29 09:59:14,669 main INFO  HelloClient:126 [EVENT] Got event SESSION_CLOSED
    2014-04-29 09:59:14,670 main INFO  HelloClient:57 Client is releasing JXIO resources and exiting