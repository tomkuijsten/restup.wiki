If you need some sample code and want to start as quickly as possible, just read the "Get started" pages:
 - [REST controllers](Get-started-(REST))
 - [Serve files](Get-started-(HTML))
 - [Custom handler](Get-started-(custom-handler))

For some more details you can read the [implementation details](Implementation-details), frequently asked questions can be found at the [FAQ](FAQ).

## Get it
Use one of the following options
 - Use [nuget](https://www.nuget.org/packages/Restup/) in visual studio and search for "restup"
 - Download latest released package [here](https://ci.appveyor.com/project/tomkuijsten/restup-hwwpp/history)
 - Download the dev package [here](https://ci.appveyor.com/project/tomkuijsten/restup-frwxx/history)
 - Or just clone this repo and build it yourself

## Release notes 

#### beta4
 - Uri matching improved (#57)
 - Added gzip and deflate support (#43)
 - Removed RestWebServer (was obsolete)
 - Fixed resolution of mime-types for static file router (#38)
 - Fixed package problems in demo projects

#### beta3
 - Skipped

#### beta2
 - Introducing RouteHandlers
 - RestWebServer is obsolete, see github wiki for more info
 - Static files can be served now
 - Basic url query strings can be used
 - The headed demo has a testing capabilities now 

#### beta1
 - Contains the reworked httpmessage which should be more flexible
 - Fixed all known bugs
 - Added headed and headless demo apps
 - Expanded demo controllers