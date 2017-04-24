Due to compiler complaints, a slight adjustment to the syntax when calling on a remote class was needed, as follows:

```RemoteClass *object = [[$c(RemoteClass) alloc] init];```

With the main difference being the usage of ```$c()```.

Under the hood, this is simply a call to ```objc_getClass```, as the symbols for this remote class will not be available at compile-time.

### Other considerations

You'll need to include a header for the remote class as you would any other local class.
