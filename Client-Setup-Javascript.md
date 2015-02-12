## Follow the setup below to get started on the client:

1 	Open Package Manager Console: **Tools -> NuGet Package Manager -> Package Manager Console**

2       At the command line PM> type:  **install-package WebApiProxyClientJS**

3 	This adds a JS folder with T4 template and a WebApiProxy.config to your project and a reference to Web Api 2 Client and Newtonsoft.JSON.  

![](https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/JSClientSetup1.JPG)


4 	Set proxy details in **WebApiProxy.config**. The **proxySettings** node has a files attribute which can be set to **single** or **multiple**. If set to multiple the template will create separate files for each JS data class that maps to the WebApi Controller and place them in the same folder it is located in. Usually you only need to specify the **endpoint address** for the meta data and the **base address** of your web api, but if you have more than one api you create a duplicate of the **<proxy>** node:

![](https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/JSWebProxyConfig.JPG)

5 	**Save** all changes and **rebuild** the project. Then right click the **WebProxy.tt** file and build the proxy classes with _“Run custom tool”_

6 	Javascript proxy data classes are generated in **WebProxy.js** under the **WebProxy.tt** file

7       Reference your **WebProxy.js** file in your page javascript file to enable **intellisense** and press **Ctrl+Shift+J** to refresh intellisense:

![](https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/JSClientIntellisense.JPG)

8       Add a reference to **JQuery.js** and the other javascript files in your HTML page:

![](https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/JSClientIndex.JPG)

9       A **<a href="https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/Jquery%203%20tier%20overview.png">3-tier design</a>** design is followed on the client. The following gives an overview:

<a href="https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/Jquery%203%20tier%20overview.png"><img src="https://googledrive.com/host/0BwwmUpymTB5WeWhkbU1iYkg3ZGs/Jquery%203%20tier%20overview.png" align="left" height="100%" width="100%" ></a>

