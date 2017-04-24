When connecting between processes on only the local machine, mach ports will be used under-the-hood. As a result, this API is only made available for macOS currently, as sandboxing prevents this for iOS and tvOS. Of course, if you have a jailbroken device, it is possible to utilise it on these OSes.

### Client

To initialise the library in the client process, call:

```
NSError *error;
NSString *serviceName = @"<unique_name>";
[DCNSClient initialiseToLocalWithService:serviceName authenticationDelegate:auth andError:&error];
```

Where:  
```auth``` is either nil, or an object that responds to ```DCNSConnectionDelegate``` to provide your own security.  
```error``` will contain information about errors setting up the library, if any.  
```serviceName``` is a unique name the server process makes classes available on.  

### Server

In the server process, call:

```
NSError *error;
NSString *serviceName = @"<unique_name>";
[DCNSServer initialiseAsLocalWithService:serviceName authenticationDelegate:auth andError:&error];
```

Where:  
```auth``` is either nil, or an object that responds to ```DCNSConnectionDelegate``` to provide your own security.  
```error``` will contain information about errors setting up the library, if any.  
```serviceName``` is a unique name to make classes available on.  

See [API: Options: Security](https://github.com/Matchstic/Distributed-Classes/wiki/API:-Options:-Security) for more information regarding security, such as how to provide your own.