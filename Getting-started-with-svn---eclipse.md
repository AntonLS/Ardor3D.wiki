Using SVN is for you if you like having access to the most recent source code to tinker, help with feature implementation or educate yourself. If you'd rather not bother with SVN, or bleeding edge code, check out the slightly more stable (and less hassle) nightly builds or the much more stable, but older, release builds.  

The below instructions are for the Eclipse IDE, however it is possible to use other IDEs such as NetBeans or IntelliJ if they suit you better. 

## The Steps

1. You will need to have JDK version 6.0 or better installed. You can get this here.
1. If you do not have Eclipse yet, head over to <http://www.eclipse.org> and get the latest stable version of the **“Eclipse IDE for Java Developers”**. It's a very simple install, just unzip it and move the resulting “eclipse” folder to your applications directory or similar. You're done.
1. Eclipse does not come with a svn client by default, so you'll need to install one. We suggest **Subclipse**. You can read all about it and get instructions on installation over at <http://subclipse.tigris.org>. Make sure you have version **1.4.1** or better. You may instead use a recent version of subversive available at <http://polarion.com>.
1. We've checked in an Eclipse “project sets” file to make the rest as easy as possible, so the next step is getting that file. In Eclipse's menu, choose **File→New→Other…** Then under the **SVN** node, choose **“Checkout Projects from SVN”**.
1. In the dialog that appears, click **“Create a new repository location”** then click **Next**.
1. Enter the URL: “<https://github.com/Renanse/Ardor3D.git>” then click **Next**.
1. Click on the **“project_sets”** node in the tree (**under /trunk**) and click **Finish**.
1. An eclipse project named **“project_sets”** will now be in your workspace. Switch to Java perspective **(Window→Open Perspective→Java or Other… then Java)** In that project will be two files: **ardor3d_subclipse.psf** and **ardor3d_subversive.psf**.
1. Right click on the **psf** for the svn plugin you installed in step 3 and choose **“Import Project Set…”**. When this finishes, if you are on a 32-bit Windows system then you'll be done! Under the newly created ardor3d-examples project are some samples you can run to test things out. If you are not using a 32-bit version of Windows or any version of Windows at all, that's fine; read on.

### Notes on Win64



If your system was built in the last couple of years, then you're probably using a 64-bit system and OS. If that's the case then follow these additional steps on top of the previous section:

   1. Change the jogl.jar native path. Do this by right-clicking on **ardor3d-jogl** and selecting **“properties”**. Open **Java Build Path→Libraries** and find **jogl.jar**. Expand it and find **Native library location**. Double-click that and change it to: ardor3d-jogl/lib/jogl/native/windows_amd64. The image to the right shows this process. Now you're good to go with Ardor 3D!

(Test to see if JOGL works by following the steps [Your First Steps](Your First Steps) - A few “Hello World” Ardor3D examples. If you can't run the examples in JOGL then this is an indication that you may have installed the 32-bit version of Java, in which case just revert the path back to _ardor3d-jogl/lib/jogl/native/windows_i586_.

### Notes on Macintosh



To get it running on a Mac, you have three additional things to setup:

1. Change the lwjgl.jar native path. Do this by right-clicking on **ardor3d-lwjgl** and selecting **“properties”**. Open **Java Build Path→Libraries** and find **lwjgl.jar**. Expand it and find **Native library location** . Double-click that and change it to: _ardor3d-lwjgl/lib/lwjgl/native/macosx_.
 2. Change the jogl.jar native path. Do this by pulling up the project properties for **ardor3d-jogl** the same way you did for the last step except with ardor3d-jogl. Then open **Java Build Path→Libraries** and find **jogl.jar**. Expand it and find **Native library location**. Double-click that and change it to: ardor3d-jogl/lib/jogl/native/macosx-universal.
3. Change swt to use the mac cocoa version or carbon version. If you are using a 64-bit mac, use the cocoa version. Make this change by opening the **properties** for ardor3d-swt like you did in the last 2 steps. Open **Java Build Path→Libraries** and remove the **windows swt.jar**. Now, click **Add Jars…** and add _ardor3d-swt/lib/swt/macosx-cocoa/swt_cocoa.jar _(or the carbon version.) Next make sure to click on the **“Order and Export”** tab and check for the newly added **swt_cocoa.jar**.

**Note:** the cocoa jar is named differently because eclipse auto-adds “start on first thread” to your runtime if you have an “swt.jar” file in your path. This causes the mac to go nuts when you are running from eclipse.

Also of note: the naming workaround allows the non-swt examples to all work on mac, but the swt examples will not work out of the box. You can get these to work by adding the -XstartOnFirstThread option to the run config, but really, I'm sure there's a better way. Hopefully we can get a mac-swt guru to help us sometime.

