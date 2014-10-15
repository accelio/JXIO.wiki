MsgPool
Creating a new MsgPool requires mapping of memory between RDMA and Java and consume time. Creating a single MsgPool which will be re-used by several consequential ClientSession is the recommended mode of work.

The JxioConnection uses a caching class: JxioResourceManager