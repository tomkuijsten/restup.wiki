Before you can start using restup, you should follow these steps:

 1. Create a new Universal project in visual studio
 2. Open the nuget package manager
 3. Make sure the "Include prerelease" option is checked
 4. Add the nuget package "restup"

OR

 2. Open the nuget console
 3. ```Install-Package Restup -Pre```

Select the following capabilities in the ```Package.appxmanifest```:
 - Internet (Client)
 - Internet (Client & Server)
 - Private Networks (Client & Server)