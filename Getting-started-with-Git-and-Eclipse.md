We strongly recommend using this method as main method to get the most recent source code. In this page we will provide all the instructions necessary to clone Ardor3d on eclipse.

##The Steps
1. You will need to have JDK version 6.0 or better installed. You can get this here.
1. If you do not have Eclipse yet, head over to <http://www.eclipse.org> and get the latest stable version of the “Eclipse IDE for Java Developers” or "Eclipse classic". It's a very simple install, just unzip it and move the resulting “eclipse” folder to your applications directory or similar. You're done.
1. Eclipse doesn't come with git client installed by default. To install a git client we recommend egit which is available to install in eclipse, in the **Install** window:
    * In the dropbox **Work with** select **"All Available Sites"**.
    * Search for Egit and install **Eclipse Egit**.

![New Repository](http://ricardoduarte.co.uk/ardor3d-pictures/egit_install.png)  
1. Once completed, go to;
    1. **File->import->Git->Projects from Git**.  
![New Repository](http://ricardoduarte.co.uk/ardor3d-pictures/git_import.png)  
    1. Select URI input the <https://github.com/Renanse/Ardor3D.git> into the URI textfield, and Press 
Next->Next, be sure to select the destination folder for Ardor3D and select Next.  
![New Repository](http://ricardoduarte.co.uk/ardor3d-pictures/git_URI_import.png)  
    1. Make sure that the radio button **Import existing projects** is selected and press Next.
    1. Press Finish and you are Done.

### Notes on Win64

If your system was built in the last couple of years, then you're probably using a 64-bit system and OS. If that's the case then follow these additional steps on top of the previous section:

   1. Change the jogl.jar native path. Do this by right-clicking on **ardor3d-jogl** and selecting **“properties”**. Open **Java Build Path→Libraries** and find **jogl.jar**. Expand it and find **Native library location**. Double-click that and change it to: ardor3d-jogl/lib/jogl/native/windows_amd64. The image to the right shows this process. Now you're good to go with Ardor 3D!

(Test to see if JOGL works by following the steps [Your First Steps](Your First Steps) - A few “Hello World” Ardor3D examples. If you can't run the examples in JOGL then this is an indication that you may have installed the 32-bit version of Java, in which case just revert the path back to _ardor3d-jogl/lib/jogl/native/windows_i586_.

![New Repository](http://ricardoduarte.co.uk/ardor3d-pictures/jogl_edit.png)

### Notes on Macintosh



To get it running on a Mac, you have three additional things to setup:

1. Change the lwjgl.jar native path. Do this by right-clicking on **ardor3d-lwjgl** and selecting **“properties”**. Open **Java Build Path→Libraries** and find **lwjgl.jar**. Expand it and find **Native library location** . Double-click that and change it to: _ardor3d-lwjgl/lib/lwjgl/native/macosx_.
 2. Change the jogl.jar native path. Do this by pulling up the project properties for **ardor3d-jogl** the same way you did for the last step except with ardor3d-jogl. Then open **Java Build Path→Libraries** and find **jogl.jar**. Expand it and find **Native library location**. Double-click that and change it to: ardor3d-jogl/lib/jogl/native/macosx-universal.
3. Change swt to use the mac cocoa version or carbon version. If you are using a 64-bit mac, use the cocoa version. Make this change by opening the **properties** for ardor3d-swt like you did in the last 2 steps. Open **Java Build Path→Libraries** and remove the **windows swt.jar**. Now, click **Add Jars…** and add _ardor3d-swt/lib/swt/macosx-cocoa/swt_cocoa.jar _(or the carbon version.) Next make sure to click on the **“Order and Export”** tab and check for the newly added **swt_cocoa.jar**.

**Note:** the cocoa jar is named differently because eclipse auto-adds “start on first thread” to your runtime if you have an “swt.jar” file in your path. This causes the mac to go nuts when you are running from eclipse.

Also of note: the naming workaround allows the non-swt examples to all work on mac, but the swt examples will not work out of the box. You can get these to work by adding the -XstartOnFirstThread option to the run config, but really, I'm sure there's a better way. Hopefully we can get a mac-swt guru to help us sometime.

