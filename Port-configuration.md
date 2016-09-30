To change the default port, which is `80`, you can simple call `ListenOnPort(int port)` when creating the configuration.

```cs
var configuration = new HttpServerConfiguration().ListenOnPort(8800);
```