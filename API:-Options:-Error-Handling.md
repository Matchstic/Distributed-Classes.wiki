In an initial attempt to help improve the reliability of the system, any exceptions rasied during execution will be passed into a global error handler block you can optionally provide.

Here, you can define whether the system should raise the exception for any error handling code you may have installed around a remote method call, or if your block will handle it.

### Syntax

To install the global error handler, call the following:

```
// The same API exists for the server and client process.
[{DCNSClient | DCNSServer} setGlobalErrorHandler:^(DCNSAbstractError *error) {
    // return YES to state this error was handled, NO to raise it.
}];
```

The API reference for ```DCNSAbstractError``` can be found [here](http://incendo.ws/projects/Distributed-Classes/Classes/DCNSAbstractError.html), which defines some properties you can check in the handler for the incoming error.

### Possible exception names

A number of exceptions can be raised in the system, from transmission errors to message encoding failures. You can expect to see the following:

- ```DCNSPortTimeoutException```; transmission of a message timed out
- ```DCNSTransmissionException```; when transmission of a message fails
- ```DCNSFailedAuthenticationException```; authentication of the remote process failed - only can be raised if access controls are in use for security.
- ```DCNSMethodSignatureException```; an object that is proxied doesn't respond to a given selector.
- ```DCNSPortCoderException```; a failure occurred when encoding or decoding a message

