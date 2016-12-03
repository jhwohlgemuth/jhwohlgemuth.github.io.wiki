I want to...
------------

 - ...[troubleshoot a failed npm install attempt](#troubleshoot-a-failed-npm-install-attempt)
 - ...[create an a local cached npm repository in a Docker container](#create-local-cached-npm-repository)
 - ...[Sync Git Forks and Branches](#sync-git-forks-and-branches)
 - ...[Install Windows Credential Helper](#install-windows-credential-helper)
 - ...[Update .gitignore and Remove Files from Repo](#update-gitignore-and-remove-files-from-repo)
 - ...[Use git/nvm/npm/apm without SSL](#use-gitnvmnpmapm-without-ssl)
 - ...[Use SSH with Git](#use-ssh-with-git)
 - ...[Use Multiple SSH key pairs with Github](#use-multiple-ssh-key-pairs-with-github)
 - ...[upload a python module to PYPI](#upload-python-module-to-pypi)
 - ...[Install WebLogic Server on Windows](#install-weblogic-server-on-windows)
 - ...[install MongoDB locally on a Windows machine](#mongodb-setup-on-windows)

Tips and Tricks
---------------
&#9733; Read the **[Zen of Python](https://www.python.org/dev/peps/pep-0020/)** by Tim Peters. It is short and worth it.
> Python is not just a programming *language* it is a programming *philosophy*.

&#9733; Start a HTTP server on port 8080 with ```python -m SimpleHTTPServer 8080```
> Python must be installed

&#9733; [Cache bust RequireJS](http://requirejs.org/docs/api.html#config-urlArgs) files by adding ```urlArgs: "bust=" + (new Date()).getTime()``` to your ```require.config(...)```
> **Tip:** Use something like ```"bust=v" + <version>``` for production

&#9733; **[Vagrant](https://www.vagrantup.com/)** stores boxes in ```~/.vagrant.d/boxes``` where ```~/``` is ```C:/Users/<User Name>/``` on Windows
> See an [example Vagrantfile](https://github.com/jhwohlgemuth/pentest-lab/blob/master/Vagrantfile) and [provisioning shell script](https://github.com/jhwohlgemuth/pentest-lab/blob/master/assets/bin/provision.sh)

&#9733; Resolve the **[Vagrant](https://www.vagrantup.com/)** provisioning error, `stdin: is not a tty`, by adding `config.ssh.shell = "bash -c 'BASH_ENV=/etc/profile exec bash'"` to your `Vagrantfile`

&#9733; Disabled DOM elements **do not fire mouse events**.

&#9733; **[nginx](http://wiki.nginx.org/Main)** is pronounced *"engine x"*

-----------------------------------------------
Troubleshoot a failed ```npm install``` Attempt
-----------------------------------------------

Clear the cache with ```npm cache clean``` and/or delete ```~\AppData\Roaming\npm\node_modules```

----------------------------------
Create Local Cached npm Repository
----------------------------------

**Using [JFrog Artifactory](https://www.jfrog.com/confluence/plugins/servlet/mobile?contentId=46107883#RunningArtifactoryOSS-ArtifactoryOSSDockerImageContents):**

    docker run -d -p 8081:8081 --name jfrog docker.bintray.io/jfrog/artifactory-oss:latest

**Using [Sonatype Nexus3](https://hub.docker.com/r/sonatype/nexus3/):**

    docker run -d -p 8081:8081 --name nexus sonatype/nexus3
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

---------------------------------
Install Windows Credential Helper
---------------------------------

If you plan to use Git without ssh, but you do not want to have to enter your password every time you push/pull:

**&#x02713;** Download and Install [Windows Credential Store for Git](https://gitcredentialstore.codeplex.com/)

**&#x02713;** Open a Git bash

**&#x02713;** Set global config variable for the credential helper: ```$ git config --global credential.helper cache```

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

--------------------------
Use [git](https://git-scm.com/)/[nvm](https://github.com/creationix/nvm)/[npm](https://github.com/npm/npm)/[apm](https://github.com/atom/apm) without SSL
--------------------------

> ```CERT_UNTRUSTED``` error when using npm

**git**:

    $ git config --global http.sslVerify false
    $ git config --global url.https://.insteadOf git://

**nvm**:

    $ export NVM_NODEJS_ORG_MIRROR=http://nodejs.org/dist

**npm**:

    $ npm config set strict-ssl=false
    $ npm config set ca null

**apm**:

    $ echo "strict-ssl = false" >> ~/.atom/.apmrc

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

**&#x02713;** Start the ssh-agent with ```eval `ssh-agent -s````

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

    origin git@USER_NAME:USER_NAME/REPO_NAME.git (fetch)
    origin git@USER_NAME:USER_NAME/REPO_NAME.git (push)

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

------------------------------------------------------------
Upload Python Module to [PYPI](https://pypi.python.org/pypi)
------------------------------------------------------------

**&#x02713;** Create [PYPI](https://pypi.python.org/pypi) account

**&#x02713;** Create a ```setup.py``` file

> ```setup.py``` contains metadata about your module and controls the install process.  See an [example](https://github.com/jhwohlgemuth/Win7ools/blob/master/setup.py)

**&#x02713;** Create a ```README.rst``` file
 
> ```README.rst``` will become the page for your module displayed on [PYPI](https://pypi.python.org/pypi).  See an [example](https://raw.githubusercontent.com/jhwohlgemuth/Win7ools/master/README.rst)

**&#x02713;** Create ```.pypirc``` and place it in ```~/``` (```C:/Users/<User Name>/``` on Windows):

> ```
[distutils]
index-servers =
    pypi

> [pypi]
username:<your PYPI username>
password:<your PYPI password>
```

**&#x02713;** Open a command prompt and set ```HOME``` variable with ```set HOME=C:/Users/<User Name>/```

**&#x02713;** Open a command prompt and navigate to root directory of ```setup.py```

**&#x02713;** Type ```python setup.py register sdist bdist_egg upload -r pypi```, press ```enter```.

**Test Module Upload Success**

**&#x02713;** Open a command prompt and type ```pip install <module name>```, press enter.

**&#x02713;** After python has started, type ``` import <module name>```

> If you do not see any errors, there is a good chance you were successful.

**Future Module Updates**

When you improve your module and want to share its wonder with the world...

 - Update the module version in ```setup.py```. See the [Sematic Versioning](http://semver.org/) website for how to version software.
 - Open a command prompt and set ```HOME``` variable with ```set HOME=C:/Users/<User Name>/```
 - Open a command prompt and navigate to root directory of ```setup.py```
 - Open a command prompt and type ```python setup.py sdist bdist_egg upload -r pypi```

> If you do not see any errors, there is a good chance you were successful.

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

------------------------
MongoDB Setup on Windows
------------------------

**&#x02713;** [Download](http://www.mongodb.org/downloads) Windows version of MongoDB

**&#x02713;** Unzip to ```C:/path/to/mongodb/```

**&#x02713;** Create ```C:/data/db```
 

**Start MongoDB Server:**
 
**&#x02713;** Open a command prompt in ```C:/path/to/mongodb/bin```

**&#x02713;** Run ```mongod```
 

> ```C:/data/db``` is the default location for MongoDB data file storage.  Without it, mongo will not work.  Its location can be changed at runtime with ```mongod --dbpath /path/to/data```.

**Once a MongoDB server is running...**

**&#x02713;** Open a command prompt in ```C:/path/to/mongodb/bin```

**&#x02713;** Run ```mongo```

> You are now using a MongoDB terminal running on a MongoDB server.  Type ```help``` for help.
