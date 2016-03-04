The restup web server is setup in a modular fashion. You start by creating a HttpServer and then you can use multiple IRouteHandlers to add functionality to that server. Each IRouteHandler has to serve it's content from a different prefix. More specific (read: longer) url prefixes will be matched first.

For example:
```cs
// all requests that follow the following pattern will be forwarded:  `/api/v001/<request>`
// the rest routehandler will receive the <request> part
httpServer.RegisterRoute("api/v001", new RestRouteHandler()); 

// all requests that do not match any of the other routes will be forwarded: `/index.html`
// the static file handler will receive the index.html part
httpServer.RegisterRoute(new StaticFileHandler("wwwroot")); 
```

