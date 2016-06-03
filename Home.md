If you need some sample code and want to start as quickly as possible, just read the "Get started" pages:
 - [REST controllers](Get-started-(REST))
 - [Serve files](Get-started-(HTML))
 - [Custom handler](Get-started-(custom-handler))

For some more details you can read the [implementation details](Implementation-details).

## Get it
Use one of the following options
 - Use [nuget](https://www.nuget.org/packages/Restup/) in visual studio and search for "restup"
 - Download beta4 package [here](https://ci.appveyor.com/project/tomkuijsten/restup/build/1.0.183/artifacts)
 - Download the dev package [here](https://ci.appveyor.com/project/tomkuijsten/restup/history)
 - Or just clone this repo and build it yourself

### Release notes (beta4)
 - Uri matching improved (#57)
 - Added gzip and deflate support (#43)
 - Removed RestWebServer (was obsolete)
 - Fixed resolution of mime-types for static file router (#38)
 - Fixed package problems in demo projects

### Release notes (beta3)
 - Skipped

### Release notes (beta2)
 - Introducing RouteHandlers
 - RestWebServer is obsolete, see github wiki for more info
 - Static files can be served now
 - Basic url query strings can be used
 - The headed demo has a testing capabilities now 

### Release notes (beta1)
 - Contains the reworked httpmessage which should be more flexible
 - Fixed all known bugs
 - Added headed and headless demo apps
 - Expanded demo controllers