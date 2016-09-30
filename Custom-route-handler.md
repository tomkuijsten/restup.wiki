The restup web server is setup in a modular fashion. You start by creating a ```HttpServerConfiguration``` and register multiple IRouteHandlers to add functionality to that server.

### IRouteHandler
If you need a custom handler, just implement a ```IRouteHandler``` and register it during the configuration creation. The handler interface has only one method:

```cs
Task<HttpServerResponse> HandleRequest(IHttpServerRequest request);
```

