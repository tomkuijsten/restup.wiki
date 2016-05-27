### Installing the nuget package

To install Restup, run the following command in the  [Package Manager Console  ](http://docs.nuget.org/docs/start-here/using-the-package-manager-console) or use the Package Manager in Visual Studio.

```
PM>  Install-Package Restup -Pre
```

### Add files

Create a "Web" folder in your project and add a file named "index.html". Put some basic html to test your page, something like:

```html
<!DOCTYPE html>
<html>
  <body>
    <h1>Running on a Windows Universal device</h1>
  </body>
</html>
```
Make sure your "index.html" is set to "Content" as build action.

### Register static file handler

```cs
var httpServer = new HttpServer(8800);
httpServer.RegisterRoute(new StaticFileRouteHandler(@"Web"));
```

### Start server

```cs
await httpServer.StartServerAsync();
```

That's it. You are now running a webserver on your Windows 10 device! You can test this by opening a browser and go to http://yourserver:8800/ and your index.html should be displayed.


