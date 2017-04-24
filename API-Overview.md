Broadly, the public API provides the following aspects:

- Initialisation of the system, for both the client and server processes.
- [Optional] Installation of a global error handler
- [Optional] Providing of security via a delegate object

### Headers

Within the source files of the system, the headers for this can all be found in ```/include```. 

It is recommended to add:

```#import <DistributedClasses.h>```

to your prefix header file (```.pch```), though as long as this header is accessible in any file that utilises a remote class, you should be fine.

### Initialisation

To setup a connection between a client and server process, please follow the documentation here:  
- [Local Machine only](https://github.com/Matchstic/Distributed-Classes/wiki/API:-Init:-Local-Machine)
- [Inter-Machine](https://github.com/Matchstic/Distributed-Classes/wiki/API:-Init:-Inter-Machine)

### Optional

Some optional aspects of the API can be enabled, which are a global error handler to avoid the need to add error handling code to each remote method call, along with security provided by a delegate object. 

Please see the following for more information:  
- [Error Handling](https://github.com/Matchstic/Distributed-Classes/wiki/API:-Options:-Error-Handling)
- [Security](https://github.com/Matchstic/Distributed-Classes/wiki/API:-Options:-Security)

### Syntax 

In addition, a slight change to the usual syntax of calling on a class is needed to avoid compiler complaints. Please see the following for this:
- [Syntax for Remote Class](https://github.com/Matchstic/Distributed-Classes/wiki/API:-Syntax-for-Remote-Class)