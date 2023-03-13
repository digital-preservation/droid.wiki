This document describes the process for patching the releases if needed. The same process can be followed to produce an incremental release over a previously released version. 

### Background: 
Until last year, we always released newer versions of DROID from the master branch, however the slf4j vulnerability issue saw us in a situation where we needed to release a patch on an existing release. It is not always possible to do this at a short notice from the master branch due to a variety of reasons. We also saw a need to patch a release version as there was an uncaught bug which was shipped. These incidents prompted us to start thinking about having the ability to release a patch over a previous release at any time with a reasonably quick turnaround.

![image](https://user-images.githubusercontent.com/4743002/224786434-69d57435-c075-4df3-ad70-c6e976974424.png)
