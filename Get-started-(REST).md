### Installing the nuget package

To install Restup, run the following command in the  [Package Manager Console  ](http://docs.nuget.org/docs/start-here/using-the-package-manager-console) or use the Package Manager in Visual Studio.

```
PM>  Install-Package Restup -Pre
```

### Create a REST controller

```cs
[RestController(InstanceCreationType.Singleton)]
public class ParameterController
{
    public class DataReceived
    {
        public int ID { get; set; }
        public string PropName { get; set; }
    }

    [UriFormat("/simpleparameter/{id}/property/{propName}")]
    public GetResponse GetWithSimpleParameters(int id, string propName)
    {
        return new GetResponse(
            GetResponse.ResponseStatus.OK,
            new DataReceived() { ID = id, PropName = propName });
    }
}
```

### Register controller on the RestRouteHandler

```cs
var restRouteHandler = new RestRouteHandler();
restRouteHandler.RegisterController<ParameterController>();
```

### Create and start server

```cs
var httpServer = new HttpServer(8800);
httpServer.RegisterRoute("api", restRouteHandler);
await httpServer.StartServerAsync();
```

That's it. You are now running a webserver hosting a REST controller on your Windows 10 device! You can test this by opening a browser and go to: http://yourserver:8800/api/simpleparameter/1/property/test.


