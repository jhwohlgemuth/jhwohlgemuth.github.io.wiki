I want to...
------------
 - ...[Use SSH with Git](#use-ssh-with-git)
 - ...[Install WebLogic Server on Windows](#install-weblogic-server-on-windows)

----------------
Use SSH with Git
----------------

Let **```REPO_NAME```** be the name of the Git repo you are working with.

Let **```USER_NAME```** be your Git user name.

Let **```LOCAL_REPO_NAME```** be the name of the local directory that you will save the repo in.

Let **```KEY_NAME```** be the name of your SSH key pair.

**Create Your SSH Key Pair**

**&#x02713;** Open a Git bash.

**&#x02713;** Generate your SSH key with ```$ ssh-keygen -t rsa -C "KEY_NAME"```

  - Enter name of file (as shown) or press "enter" for defaults.  If you only intend to use one key, the default setting may be best.

  - Enter your passphrase twice.

**&#x02713;** Start the ssh-agent with

    eval `ssh-agent -s`

**&#x02713;** Add your ssh identity with ```ssh-add ~/.ssh/KEY_NAME```
    
> You can check existing identities with ```ssh-add -l``` and clear identities with ```ssh-add -D```

**Next you need to add your public ssh key to your GitHub account: [Add ssh key to GitHub](https://help.github.com/enterprise/11.10.340/admin/articles/adding-an-ssh-key-for-shell-access/)**

> On Windows ```~/.ssh``` is ```C:/Users/<USER_NAME>/.ssh```

**Finally, you need to configure your push URL for SSH access.**

First, check you current remote push URLs:

    $ git remote -v

You should something like:

    origin https://github.com/USER_NAME/REPO_NAME.git (fetch)
    origin https://github.com/USER_NAME/REPO_NAME.git (push)

Your end goal is to see something like:

    origin git@github.com:USER_NAME/REPO_NAME.git (fetch)
    origin git@github.com:USER_NAME/REPO_NAME.git (push)

To this end we need to change the remote's URLs:

    $ git remote set-url origin git@USER_NAME:USER_NAME/REPO_NAME.git

Test SSH connection:

    ssh -T git@github.com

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
