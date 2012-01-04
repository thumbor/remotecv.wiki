remotecv depends on a number of C/C++ libraries as well as some python packages.

The python packages will be installed with remotecv when you install it (via PIP).

Before installing it, you should make sure the C/C++ dependencies have been satisfied. After satisfying these dependencies, head to the [[Installing]] page.

## C/C++ Dependencies

Quite obviously, remotecv depends on the OpenCV library. Instructions on how to install it can be found in the  Install Guide Page(http://opencv.willowgarage.com/wiki/InstallGuide).

In order to unleash remotecv true power, though, you should use OpenCV with it's sidekick ThreadingBuildingBlocks (TBB). TBB install is beyond the scope of this document, but it's documentation can be found at http://threadingbuildingblocks.org/documentation.php.

Finally, remotecv uses ZeroMQ as it's tcp server library. You need to install ZeroMQ before installing remotecv. More info on installing remotecv can be found at its install guide page (http://www.zeromq.org/intro:get-the-software).