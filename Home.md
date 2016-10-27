### 1.  Installing the Plug-In

You can download the plugin from here:

[http://plugins.netbeans.org/plugin/69469/logmx-gotosource](http://plugins.netbeans.org/plugin/69469/logmx-gotosource)

or directly from the repo:

* <a href='https://github.com/GIngleby16/LogMXNetBeans/raw/master/net-ingleby-logmx-plugin.nbm'>net-ingleby-logmx-plugin.nbm</a>
* <a href='https://github.com/GIngleby16/LogMXNetBeans/raw/master/net-ingleby-logmx.nbm'>net-ingleby-logmx.nbm</a>

In the NetBeans IDE goto Tools/Plugins.  Select the Downloaded Tab and use the "Add Plugins" button to add the two downloaded files. Then click the Install button.  Accept the License agreements etc.

![](https://github.com/GIngleby16/WikiImages/blob/master/Screenshot%202016-10-20%2023.24.31.png?raw=true)

### 2.  Configuring the plugin

Open the NetBeans Preferences and Select the Miscellaneous Pane.  There should be a LogMX tab/sub-pane.

![](https://github.com/GIngleby16/WikiImages/blob/master/Screenshot%202016-10-20%2023.36.55.png?raw=true)

**Enable Plugin**

> Check to enable the plugin, it will listen on the specified address/port.   
> Uncheck to disable the plugin without actually uninstalling it.  LogMX will not be able to view source-code

**Listen on address**

> This needs to match the address specified in LogMX.    
> Can be either a hostname or an IP address.  
> Usually set to "127.0.0.1" (IP v4), "::1" (IP v6), or "localhost" (IP v4/v6). 

**Listen on port**

> This needs to match the TCP port specified in LogMX.   
> No default port for NetBeans has been specified, I suggest using 7790.  


Currently, LogMX does not officially support NetBeans - I suggest using either the Eclipse or IntelliJ IDEA fields for now.  Either will work as long as the address/port match those configured in the NetBeans Plugin.

![](https://github.com/GIngleby16/WikiImages/blob/master/Screenshot%202016-10-20%2023.49.45.png?raw=true) 

### Using the Plugin

Once LogMX and your IDE are both configured correctly you can use the LogMX GotoSource feature.
When viewing a stack trace (bottom of main window)

* Move your muse over a stack trace line to display (inside a tooltip) the source preview for the hovered stack line.  The source code is retrieved from your NetBeans workspace.  

* Click on a stack trace line to bring up your NetBeans IDE, displaying the file and line matching the clicked stack line.
 
![](https://github.com/GIngleby16/WikiImages/blob/master/logmx_usage.png?raw=true)

# To function correctly the project that contains the source file must be open in the IDE (the actual source file does not have to be open).