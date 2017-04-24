In this system, security is provided by a delegate object that responds to ```DCNSConnectionDelegate```, with its corresponding API reference to be found [here](http://incendo.ws/projects/Distributed-Classes/Protocols/DCNSConnectionDelegate.html).

By default, the system will create an object of type ```DCNSBasicAuthentication``` to use for security, which will setup the usage of ChaCha20+Poly1305 to encrypt messages sent between processes. This class is publicly available, with an API reference [here](http://incendo.ws/projects/Distributed-Classes/Classes/DCNSBasicAuthentication.html), if you wish to configure it yourself when initialising the system.

Regardless of how security is provided, a 256-bit session key will be negotiated at the initial connection between processes via Diffie-Hellman, which in turn is provided to the security delegate as needed.

### Access controls

It is possible to add access controls into the system via your own delegate class, by implementing:

```
- (nonnull NSData *)authenticationDataForComponents:(nonnull NSArray *)components andSessionKey:(nonnull char *)key;
- (BOOL)authenticateComponents:(nonnull NSArray *)components withData:(nonnull NSData *)data andSessionKey:(nonnull char *)key;
```

The former allows you to generate data that will be appended to a message, such as a MAC or the addition of a username/password combination; what you provide is up to you. The latter authenticates this additional data on the remote end.

### Encryption

Before a message is sent, the delegate object will be called upon to encrypt data, and conversely when received to decrypt it. 

To provide this, you can override:

```
- (nonnull NSData *)encryptData:(nonnull NSData *)plaintext andSessionKey:(nonnull char *)key;
- (nonnull NSData *)decryptData:(nonnull NSData *)ciphertext andSessionKey:(nonnull char *)key;
```

With the return result being the result of the encryption/decryption. Note that all of the message excepting two ```unsigned int```s prefixing it will be encrypted.