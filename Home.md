I want to...
------------

 - ...[troubleshoot a failed npm install attempt](#troubleshoot-a-failed-npm-install-attempt)
 - ...[create an a local cached npm repository in a Docker container](#create-local-cached-npm-repository)
 - ...[Sync Git Forks and Branches](#sync-git-forks-and-branches)
 - ...[Use SSH with Git](#use-ssh-with-git)
 - ...[Use Multiple SSH key pairs with Github](#use-multiple-ssh-key-pairs-with-github)
 - ...[Install WebLogic Server on Windows](#install-weblogic-server-on-windows)

---------------------------
Sync Git Forks and Branches
---------------------------

**Manage Changes to a Cloned Repo Using Branches**

To make changes to a cloned repo's default configurations, you should first create a branch:

```bash
$ git branch <branch-name>
$ git checkout <branch-name>
```
    
> **Tip:** The shorthand for creating and checking out a branch is ```git checkout -b <branch-name>```

Creating a branch will allow you to make changes to repo clone and still integrate future improvements by checking out your local branch and merging with the source repo master branch:

    $ git checkout <branch-name>
    
...make changes and commit the changes, then
    
    $ git merge master
    $ git pull origin master
    
> After you have merged your branch with the master branch, sync with the source repo using

> ```git pull origin master```

**Create a Repo Fork**

Forking need only be done once, after the initial fork setup a standard ```git clone``` would be all that is required.

**&#x02713;** Log into your GitHub account.

**&#x02713;** Navigate to the repo you wish to fork

**&#x02713;** Click **fork**

**&#x02713;** Clone your fork on your local machine

**&#x02713;** Add the source repo as a remote named ```upstream```

**Tip:** Verify remotes with ```git remote -v```

**Sync a Repo Fork**

**&#x02713;** Fetch the current state of the source repo

    $ git fetch upstream
    
**&#x02713;** If not already on ```master```, checkout out your local ```master``` branch

    $ git checkout master
    
**&#x02713;** Merge the current workflow with your project files

    $ git merge upstream/master
    
> **Tip:** To simplify the syncing process, you could add an alias to your ```.gitconfig```:

    [alias]
        sync-fork = !git fetch upstream && git merge upstream/master

The alias above would be run via ```git sync-fork```

> **Git Help:**
[Fork a repo](https://help.github.com/articles/fork-a-repo/) & 
[Syncing a fork] (https://help.github.com/articles/syncing-a-fork/)

--------------------------------------------
Update .gitignore and Remove Files From Repo
--------------------------------------------

**&#x02713;** Add a regular expression to ```.gitignore``` file:

    # Ignore SOME_DIR directory
    /SOME_DIR
    
**&#x02713;** Remove the items you want to ignore from Git repo cache:

    $ git rm -r --cached SOME_DIR
    
```-r``` tells Git to remove files recursively.

```--cached``` tells Git to only remove files from the index tree (translation: *"your working directory files will not be touched"*).

**&#x02713;** Commit and push:

    $ git commit -m "Started ignoring SOME_DIR"
    $ git push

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

--------------------------------------
Use Multiple SSH key pairs with Github
--------------------------------------

To use multiple SSH key pairs, you will need to create a config file in the .ssh directory that can tell the software which credential to use for which account.

**&#x02713;** Open a Git bash and create a config file:

    $ cd ~/.ssh/
    $ touch config

> The idea of the config file is that you can set aliases for your SSH accounts and specify which domains the aliases apply to.

**Example ```~/.ssh/config``` File**

    #Settings for first account
    Host SSH_ALIAS_ONE
	    Hostname github.com
	    User git
	    IdentityFile ~/.ssh/KEY_NAME_ONE

    #Settings for second account
    Host SSH_ALIAS_TWO
	    Hostname github.com
	    User git
	    IdentityFile ~/.ssh/NAME_TWO

    #Default settings
    Host github.com
	    Hostname github.com
	    User git
	    IdentityFile ~/.ssh/id_rsa

**&#x02713;** Test your SSH connection with ```$ ssh -T SSH_ALIAS_ONE```

> If you use the standard domain, ```git@github.com```, the default SSH key will be used.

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
