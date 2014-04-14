# remotecv - Remote OpenCV

remotecv is a queued mechanism to run OpenCV computations and store them for later usage.

Currently, Thumbor (https://github.com/globocom/thumbor/wiki) uses remotecv to outsource facial or feature detection, but nothing stops you from integrating it into your product.

remotecv supports both [PyRes](https://github.com/binarydud/pyres) and [Celery](http://www.celeryproject.org/) for queueing back-end.

In order to unleash the full power of remotecv, OpenCV should be installed with ThreadingBuildingBlocks (TBB) support. More in the [[Requirements]] page.

* [[Usage]]
* [[Requirements]] and [[Installing]]
* [[Release Notes]]
* [[Licensing]]