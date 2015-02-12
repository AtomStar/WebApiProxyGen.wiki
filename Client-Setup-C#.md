## Follow the setup below to get started on the client:

1 	Open Package Manager Console: **Tools -> NuGet Package Manager -> Package Manager Console**

2       At the command line PM> type:  **install-package WebApiProxyClient**

3 	This adds a WebProxy folder with T4 template and a WebApiProxy.config to your project and a reference to Web Api 2

![](https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/Client2.JPG)


4 	Set proxy details in **WebApiProxy.config**. Usually you only need to specify the **endpoint address** for the meta data and the **base address** of your web api, but if you have more than one api you create a duplicate of the **<proxy>** node:

![](https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/WebApiProxyConfig.JPG)

5 	**Save** all changes and **rebuild** the project. Then right click the **WebProxy.tt** file and build the proxy classes with _“Run custom tool”_

6 	Proxy classes are generated in **WebProxy.cs** under the **WebProxy.tt** file

7       Do a test:

![](https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/ClientBtnTest.JPG)


