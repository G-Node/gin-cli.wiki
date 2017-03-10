Prerequisites
=============

Using the gin command line client requires an activated gin account. 
You can register via the the G-Node web page at
	https://gin.g-node.org

Download gin client
===================

You can download standalone gin command line clients for Linux and Windows from

https://gin.g-node.org/dl/gin-v0.3-win32.zip

Contains the gin commandline client, a setup script and
the required git and git annex binaries.

https://gin.g-node.org/dl/gin-v0.3-linux64.tar.gz

Contains the gin commandline client and a setup script.
This assumes, that you have git and git annex (version 6)
already installed on your system.

https://gin.g-node.org/dl/gin-v0.3-linux64-bundle.tar.gz

Contains the gin commandline client, a setup script and 
the required git and git annex binaries.
Use this bundle if you are unsure about your installation
of git and git annex


Setup Windows client
====================

After you have downloaded and extacted the file to a directory of your choice,
start `gin.bat`.

This will open a terminal set up to work with the gin commandline client. Gin commands
will only work in this terminal but not in other terminals.


Setup Linux client (Bundle version)
===================================

After you have downloaded and extracted the file to a directory of your choice,
start a terminal from the extracted folder and execute `./makeconfig.sh`.
This will setup your current terminal for proper usage of the gin commandline client.


Setup Linux client
==================

TBD


Basic usage
===========

The gin commandline client will only work in the terminal, which has been
set up by the setup script.

You can find a description of the commands of gin-cli
at
https://github.org/G-Node/gin-cli

or
by typing `gin help` at the commandline.


Quickstart tutorial
===================
```
This is an quickstart tutorial where nearly nothing is explained.
Its for you to get a feel for the usage, but it is highly encouraged to
read through the proper tutorial.

# login with your gin account user
gin login demo
Password: *****

# create a repository
gin create project2016

# get gin repository from the server
gin get demo/project2016

# move into repository and add file
cd project2016
[add files to repository]

# upload new file to the server
gin upload

# fetch any repository updates from the server
gin download
```

Tutorial where stuff gets actually explained
============================================

```
# login with your user; in our example the user is called "demo"

	gin login demo
	Password: *****

# user demo has been logged in. Any previously logged in user has been logged out automatically.

# One thing to note is, that a new repository cannot be created from within an
# existing directory. It has to be created at the server and fetched to properly
# set up the contents of the repository, before files can be added.

# first move to a directory where you want to create a new repository.
# create a new repository called "project2017" on the server.
# the combination of "username/repositoryname" has to be unique.
# use only ASCII characters as "repositoryname"

	gin create project2017

# initial get the created repository from the server.
# get always requires the unique combination of "username/repositoryname"

	gin get demo/project2017

# now you can move into the repository and add files and directories

	cd project2017
	[add files to repository]

# Any changed files can be uploaded to the server using the `upload` command.

	gin upload

# If the contents of your repository have been updated e.g. by uploading
# changes from another workstation, you can update any local repository
# using the "download" command.

	gin download

# You can add collaborators to your repository via the repository settings 
# at the gin homepage (https://gin.g-node.org).


Advanced commands
=================

Take a look at these commands to get the most out of the gin client!

# display the change history of a current directory

	git log
```