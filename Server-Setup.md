## Follow the following steps to setup the server:
1 Open Package Manager Console: **Tools -> NuGet Package Manager -> Package Manager Console**

2	At the command line PM> type:  **Install-Package WebApiProxyServer**

This adds a reference to **WebApiProxyGen** and **WebApi2**

3 Register a route for the **MetadataHandler**  in **App_Start -> WebApiConfig.cs**:

<a href="http://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/serveraddhandler.jpg">![](http://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/serveraddhandler.jpg)</a>

4 Add a **controller** to the Controllers folder similar to the below:

![](http://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/serversamplecontroller.jpg)

5 **NOTE:** In the above, **the PersonController property added to the Person class is very important.** It is used by the client T4 template to generate the controller methods for the Person class on the client. 

6 Save all and check if your metadata endpoint at, for example, **http://localhost:54539/api/meta**  returns any data.