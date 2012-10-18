Running some examples

This article assumes you have read and **completed the steps** in [Getting Started with GIT + Eclipse](Getting Started with Eclipse and GIT).  
(If you use NetBeans you should still be able to follow. )

So you have successfully checked out the absolute latest source code, using the Eclipse IDE and raw GIT?  
Great, next open up the project called **ardor3d-examples**:

There are several ways in Eclipse to view your project files.  

I strongly suggest to use the “Package Explorer”.  
If you dont already have it you can open it using “Window → Show View → Other…” and filter for “package explorer”.

You should see the following list of projects:

* ardor3d-animation
* ardor3d-awt
* ardor3d-core
* ardor3d-collada
* ardor3d-effects
* **ardor3d-examples**
* ardor3d-extras
* ardor3d-jogl
* ardor3d-lwjgl
* ardor3d-swt
* ardor3d-ui

Open up the one called **ardor3d-examples**  
You should see the following nodes in the project:

* **src/main/java**
* src/main/resources
* JRE System Library [JavaSE-1.6 ( or similar )]
* src
* ardor3d-examples.iml
* assembly.xml
* nbactions.xml
* pom.xml

**src/main/java** contains all the Java code for the examples.  
**src/main/resources** contains all the textures (images) and models (collada and obj format) for the examples.

1. Open up the node **src/main/java**  
1. Open up the package **com.ardor3d.example**  
1. You should see a Java file called **ExampleRunner.java**  
1. Right click on it and select “Run as → Java Application”

This is should open up a helpful Window listing all the available examples. This is the best way to get a glimpse of what Ardor3D is capable of and a great source of inspiration for your own projects.

### **Note:** that you can move around in the 3D view using First Person Shooter style controls:

* W and S moves forward and backward.
* A and D moves side ways.
* click and drag the mouse to turn the camera.

## Let's look at some code
Let's take a look at the source code of **BoxExample**.
Its source code is located in the package: **com.ardor3d.example.basic** The file is called **BoxExample.java**  
`
public class BoxExample extends ExampleBase {

    /** Keep a reference to the box to be able to rotate it each frame. */
    private Mesh box;

    /** Rotation matrix for the spinning box. */
    private final Matrix3 rotate = new Matrix3();

    /** Angle of rotation for the box. */
    private double angle = 0;

    /** Axis to rotate the box around. */
    private final Vector3 axis = new Vector3(1, 1, 0.5f).normalizeLocal();

    public static void main(final String[] args) {
        start(BoxExample.class);
    }

    @Override
    protected void updateExample(final ReadOnlyTimer timer) {
        // Update the angle using the current tpf to rotate at a constant speed.
        angle += timer.getTimePerFrame() * 50;
        // Wrap the angle to keep it inside 0-360 range
        angle %= 360;

        // Update the rotation matrix using the angle and rotation axis.
        rotate.fromAngleNormalAxis(angle * MathUtils.DEG_TO_RAD, axis);
        // Update the box rotation using the rotation matrix.
        box.setRotation(rotate);
    }

    @Override
    protected void initExample() {
        _canvas.setTitle("Box Example");

        // Create a new box centered at (0,0,0) with width/height/depth of size 10.
        box = new Box("Box", new Vector3(0, 0, 0), 5, 5, 5);
        // Set a bounding box for frustum culling.
        box.setModelBound(new BoundingBox());
        // Move the box out from the camera 15 units.
        box.setTranslation(new Vector3(0, 0, -15));
        // Give the box some nice colors.
        box.setRandomColors();
        // Attach the box to the scenegraph root.
        _root.attachChild(box);

        // Add a texture to the box.
        final TextureState ts = new TextureState();
        ts.setTexture(TextureManager.load("images/ardor3d_white_256.jpg", Texture.MinificationFilter.Trilinear, true));
        box.setRenderState(ts);

        // Add a material to the box, to show both vertex color and lighting/shading.
        final MaterialState ms = new MaterialState();
        ms.setColorMaterial(ColorMaterial.Diffuse);
        box.setRenderState(ms);
    }
}
`
