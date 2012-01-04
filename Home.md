# remotecv - Remote OpenCV

remotecv is a TCP server that outsources the execution of OpenCV actions to different processes.

It can be easily scaled using HAProxy (http://haproxy.1wt.eu/) or any other load balancer that supports TCP.

Currently, Thumbor (https://github.com/globocom/thumbor/wiki) uses remotecv to outsource facial or feature detection, but nothing stops you from integrating it into your product.

remotecv uses ZeroMQ (http://www.zeromq.org/) to perform socket (TCP) operations. Integrating using ZeroMQ is extremely simple. If you want to integrate it check the [[Integration]] page.

In order to unleash the full power of remotecv, OpenCV should be installed with ThreadingBuildingBlocks (TBB) support. More in the [[Requirements]] page.

* [[Usage]]
* [[Requirements]] and [[Installing]]
* [[Integration]]
* [[Logging]]
* [[Release Notes]]
* [[Licensing]]