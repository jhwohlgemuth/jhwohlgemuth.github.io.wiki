I want to...
------------
 - ...[Install WebLogic Server on Windows](#install-weblogic-server-on-windows)

----------------------------------
Install WebLogic Server on Windows
----------------------------------

**&#x02713;** [Download WebLogic Server version 12.1.3](http://www.oracle.com/technetwork/middleware/weblogic/downloads/index.html)

**&#x02713;** Extract ZIP contents to ```C:/path/to/wls```.  This will create a base directory named something like ```C:/path/to/wls/wls12130```.

**&#x02713;** Setup ```JAVA_HOME``` and ```MW_HOME``` variables in the current shell:

    set JAVA_HOME=C:\PROGRA~1\Java\jdk1.7.0_67
    set MW_HOME=C:\path\to\wls\wls12130

> **Note:** Your JAVA_HOME will difer based on your JDK version.

**&#x02713;** Run the installation configuration script in the ```MW_HOME``` directory:
> Select 'N' when asked to create a new domain

    configure.cmd

> This step is only required to be run **once** (if you move the installation to another location/machine, it will need to be run again)

**&#x02713;** Create a new WebLogic Server domain and start the WebLogic Server:

> It is recommended that you create domains outside of ```MW_HOME```

    mkdir C:\path\to\mydomain
    cd C:\path\to\mydomain
    %JAVA_HOME%\bin\java.exe %JAVA_OPTIONS% -Xmx1024m -XX:MaxPermSize=256m weblogic.Server

> **Note:** You can also create the domain by invoking the GUI configuration wizard ```%MW_HOME%/wlserver/common/bin/config.cmd```

**&#x02713;** Navigate to 'http://localhost:7001/console' to administer the server.

**Full code for installing WLS on Windows:**

```bat
set JAVA_HOME=C:\PROGRA~1\Java\jdk1.7.0_67
set MW_HOME=C:\home\myhome\mywls\wls12130
cd %MW_HOME%
configure.cmd
mkdir C:\path\to\mydomain
cd C:\path\to\mydomain
%JAVA_HOME%\bin\java.exe %JAVA_OPTIONS% -Xmx1024m -XX:MaxPermSize=256m weblogic.Server
```

> **Tip:** You can set the Domain name and Server name with ```Dweblogic.Domain``` and  ```Dweblogic.Name``` flags,
respectively.
