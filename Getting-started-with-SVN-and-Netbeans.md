Download the source using SVN if you like having access to the most recent source code to tinker, help with feature implementation, or educate yourself. If you'd rather not bother with SVN, or bleeding edge code, check out the slightly more stable (and less hassle) nightly builds or the much more stable, but older, release builds.

The instructions below are for the NetBeans IDE, however it is possible to use other IDEs such as IntelliJ or Eclipse if they suit you better.

## Prerequisites

1. You will need to have JDK version 6.0 or better installed. You can get this [here](http://java.sun.com/javase/downloads/widget/jdk6.jsp).
1. You will need Subversion installed. You can get this [here](http://subversion.tigris.org/) .
1. If you do not have NetBeans yet, head over to www.netbeans.org and get the latest stable version of the “IDE. It's a very simple install, just download the installer for your operating system or the portable zip version. If you choose the zip version : unzip it and move the resulting “netbeans” folder to your applications directory or similar. You're done.

## Checkout

1. To download the source code, go in the menu: **Team>Subversion>Checkout** and fill in the different needed parameters:
   1. Repository Url: https://github.com/Renanse/Ardor3D.git
   1. Leave user and password blank for anonymous login.
   1. Click Next.
1. On the next panel Browse for the appropriate Repository Folder. Choose Trunk for the latest code, or choose a previous version under Tags.
1. Choose the directory in which you will upload the files. Click Finish.

## Building

In order to build the project, you many need to acquire the following libraries:

* easymock
* easymockclass extension
* guava
* jdom
* jogl
* lwjgl

**Tip:** Netbeans handle maven project without any extra configuration (relying on an embedded Maven3). If you want to switch to your local maven installation (if it's not in the system path) go in tools → options → miscellaneous → maven
