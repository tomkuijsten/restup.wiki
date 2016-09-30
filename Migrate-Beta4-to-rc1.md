There are a couple of breaking changes in rc1.

### Namespaces
The "Devkoes" prefix is removed from all namespaces.

### API changes

The ```cs HttpServer.RegisterRoute``` is removed.  
The ```cs HttpServer(int port)``` is obsolete and will be removed in the stable release.

### New HttpServer sample

To support unified configuration we moved to a slightly different approach of creating a ```HttpServer```. This sample was used until beta4:

```cs
var httpServer = new HttpServer(8800);
httpServer.RegisterRoute("api", restRouteHandler);
await httpServer.StartServerAsync();
```

And this will be replaced in rc1 with:

```cs
var configuration = new HttpServerConfiguration()
  .ListenOnPort(8800)
  .RegisterRoute("api", restRouteHandler)
  .EnableCors();

var httpServer = new HttpServer(configuration);
await httpServer.StartServerAsync();
```