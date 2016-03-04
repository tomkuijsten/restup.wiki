# Samples

There are two samples, [HeadedDemo](src/HeadedDemo) and [HeadlessDemo](src/HeadlessDemo). They use the [RestRouteHandler](src/WebServer/Rest/RestRouteHandler.cs) to serve the controllers in the [DemoControllers](src/DemoControllers) project and the [StaticFileHandler](src/WebServer/File/StaticFileRouteHandler.cs) to serve the content in the [StaticFiles](src/DemoStaticFiles) project.

The HeadedDemo also contains a xaml rest client and a web view that points at the url you send to the server for easy testing.