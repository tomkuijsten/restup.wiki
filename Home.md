# Design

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

## Using the rest route handler

We're all coders, so I'll explain in a way a coder understands best... sample code :)

```cs
using Devkoes.Restup.WebServer;
using Devkoes.Restup.WebServer.Rest;
using Devkoes.Restup.WebServer.Http;

private async Task InitializeWebServer()
{
    HttpServer httpServer = new HttpServer(80); // defaults to 8800
    
    var restRouteHandler = new RestRoutehandler();
    restRouteHandler.RegisterController<ParametersController>();
    httpServer.RegisterRoute(restRouteHandler);       
    
    await httpServer.StartServerAsync();
}

```
```cs

[RestController(InstanceCreationType.Singleton)]
public class ParametersController
{
  [UriFormat("/parameters/{parameterId}")] 
  public PostResponse CreateUser(int parameterId, [FromBody] string parameterValue) 
  {
    return new PostResponse(PostResponse.ResponseStatus.Created, $"/users/{userId}"); 
  }
}
```

## Using the static file handler

```cs
using Devkoes.Restup.WebServer;
using Devkoes.Restup.WebServer.File;
using Devkoes.Restup.WebServer.Http;

private async Task InitializeWebServer()
{
    HttpServer httpServer = new HttpServer(80); // defaults to 8800
    
    var staticFileHandler = new StaticFileHandler("wwwroot"); // this will be relative to where the app is installed (Package.Current.InstalledLocation.Path)
    
    httpServer.RegisterRoute(staticFileHandler);
    
    await webserver.StartServerAsync();
}

```