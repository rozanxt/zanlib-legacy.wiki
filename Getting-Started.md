### Initial setup

The first thing you have to do before using ZanLibrary is setting up your development environment. I recommend using [Eclipse](https://eclipse.org/) as the tutorials in this wiki will be based on it. Download the latest version of ZanLibrary and LWJGL 3 either from this [repository](https://github.com/rozanxt/zanlib) or from the [official LWJGL website](http://www.lwjgl.org/download). For ZanLibrary, you only need the latest _zanlib-#.#.#.jar_ file located in the [release](https://github.com/rozanxt/zanlib/tree/master/ZanLibrary/release) folder. I will serve an external link for this file soon, so you don't have to download the whole repository.

If you're using Eclipse, create a new Java project. Put the libraries into a folder in the project, for example _lib/zanlib_ and _lib/lwjgl_, then link them to the build path by right-clicking on the project directory (Properties -> Java Build Path -> Libraries -> Add JARs...) and selecting _lib/zanlib/zanlib-#.#.#.jar_ and _lib/lwjgl/jar/lwjgl.jar_. Next, edit the native library location of _lwjgl.jar_ and set its path to _lib/lwjgl/native_.

That's it! Now you can start using ZanLibrary. In this tutorial, we will create a basic program displaying a colored triangle while explaining each of ZanLibrary's important calls.

### Creating a window

ZanLibrary consists of several modules, one of which is the core module based on a class called **CoreEngine**. Every program running ZanLibrary contains an instance of CoreEngine which is in charge of handling the window and game loop. Although LWJGL 3 supports multiple windows, ZanLibrary is currently only able to create one main window. This will be changed in future releases.

To start coding, create a Java class (which will be referred as _SampleCore_ in this tutorial) extending _zan.lib.core.CoreEngine_ and put the main method into it. There, create an instance of SampleCore and call `run()` on it afterwards. You can now run the program as an application to test it.

    package zan.lib.sample;

    import zan.lib.core.CoreEngine;

    public class SampleCore extends CoreEngine {

        public static void main(String[] args) {
            SampleCore core = new SampleCore();
            core.run();
        }

    }

By now, you should see a blank window and a message saying _"Warning in 'CoreEngine': No panels set!"_ in your console. This was expected as you need to initialize your class with a panel first before running it. **Panels** are classes which extends the abstract _zan.lib.core.BasePanel_ class in the core module and therefore inherit the methods: `init()`, `destroy()`, `update(double time)` and `render(double ip)`. Those methods will be called by CoreEngine respectively.

Close the test program and create another class extending BasePanel (referred as _SamplePanel_). Every subclass of BasePanel has to override the methods mentioned above. For this tutorial, add a field of the type SampleCore in the SamplePanel class.

    package zan.lib.sample;

    import zan.lib.core.BasePanel;

    public class SamplePanel extends BasePanel {

        private SampleCore core;

        public SamplePanel(SampleCore core) {
            this.core = core;
        }

        @Override
        public void init() {
            // methods to be called at start
        }

        @Override
        public void destroy() {
            // methods to be called at end
        }

        @Override
        public void update(double time) {
            // game logic
        }

        @Override
        public void render(double ip) {
            // drawing methods
        }

    }

Now, add `core.setPanel(new SamplePanel(core))` to the main method before `core.run()`.

There are several methods you can call before running SampleCore to modify its properties. The most important calls are probably `core.setTitle(String title)` and `core.setScreenSize(int width, int height)` to change the window title and size. As CoreEngine handles the main loop of the game, you can also call `core.setTargetUPS(double ups)` or `core.setTargetFPS(double fps)` to set the preferred updates per second and frames per second of your game. Those methods can also be called mid-game through the SampleCore reference in SamplePanel. You can look up other useful SampleCore methods in the _ZanLibrary documentation_.

### Displaying graphics

Heading to the basics of graphics using ZanLibrary. As mentioned in the introduction, ZanLibrary includes a wrapper which simplifies the use of OpenGL, making it easy for those who aren't familiar with it. In case you want to use OpenGL normally, you can just do it using LWJGL 3's implementation of OpenGL. Note that CoreEngine already creates an OpenGL context for you.

Start with creating an instance of _zan.lib.gfx.shader.DefaultShader_ in SamplePanel and invoking the method `loadProgram()` on it.

    public void init() {
        shader = new DefaultShader();
        shader.loadProgram();

        ...
    }

**DefaultShader** is a class designed to handle every drawing related process. With `loadProgram()`, DefaultShader will load a standard shader for OpenGL capable of displaying simple 2D and 3D graphics. To modify the shader, you can create a subclass of DefaultShader which will be explained further in another article.

Now, we will set up the **viewport** and **projection** of OpenGL. Viewport is the area of the window where OpenGL is supposed to draw the contents. Usually, you want to set it according to the window size. As for projection, you can imagine it as the way how OpenGL should project the objects we define in the virtual world to the screen. Fortunately, ZanLibrary's ViewPort class handles both automatically for you! For this tutorial we will use _zan.lib.gfx.view.ViewPort2D_ to display 2D graphics using orthogonal projection.

    viewPort = new ViewPort2D(0, 0, core.getScreenWidth(), core.getScreenHeight());
    viewPort.showView();
    viewPort.projectView(shader);

Note that SampleCore has three different kind of methods which return the screen's width (and height respectively) : `getMonitorWidth()`, `getWindowWidth()` and `getScreenWidth()`. _Monitor width_ is your device's horizontal screen resolution in pixels, while _window width_ describes the game's default screen width in windowed mode. _Screen width_ is the actual width of your game's screen, that's why we use it for the viewport.

ZanLibrary manages graphic objects with a class called _zan.lib.gfx.obj.VertexObject_. Objects in OpenGL are defined by points in virtual space, the so-called **vertex/vertices**. VertexObject stores the data (e.g. position data) of those vertices as well as the way to display them. Two points form a line, three a triangle and more points can form a polygon. As every polygon can be subdivided into triangles, it is common that OpenGL objects only consists of triangles.

We will now construct our triangle by defining the position and color of each vertex in a float array.

    final float[] vertices = {
        -0.6f, -0.4f, 1.0f, 0.0f, 0.0f,    // first vertex, colored red
         0.6f, -0.4f, 0.0f, 1.0f, 0.0f,    // second vertex, colored green
         0.0f,  0.6f, 0.0f, 0.0f, 1.0f     // third vertex, colored blue
    };

The first two values in a row describe the position of the vertex in 2D cartesian coordinate system (x and y respectively) while the other three specify the color of the vertex as RGB value (red, green, blue) ranging between 0.0 and 1.0. Using the default settings of ViewPort2D, the origin is placed in the center of the screen and one unit length is equivalent to one half of the screen's height.

Next, we will define an index array. This can be thought as the order of how those vertices should be traversed. As we only have three vertices all of which should only be traversed once, we can just tell our VertexObject to traverse them sequential.

    final int[] indices = {0, 1, 2};    // traverse the first vertex, then the second and third one

Now, we can finally create our VertexObject.

    object = new VertexObject(vertices, indices);
    object.setAttributes(2, 0, 3, 0);
    object.setDrawMode(VertexObject.GL_TRIANGLES);

In `setAttributes(int coords, int normals, int colors, int texcoords)` we specify the structure of our vertex array. As mentioned above, it consists of **two position coordinates** and **three color values**. We haven't added any normal or texture coordinates data, so just set them to zero. Note that vertex data should be specified in the order given above. You can change the drawing mode of the VertexObject using the `setDrawMode(int mode)` method. The static final fields for drawing modes in the VertexObject class is identical to those in OpenGL and it is set to `VertexObject.GL_TRIANGLES` by default. You can also create your VertexObject using one single line: `object = new VertexObject(vertices, indices, 2, 0, 3, 0, VertexObject.GL_TRIANGLES)`.

To render your VertexObject, simply call `object.render(shader)` in the `render()` method of SamplePanel. Make sure to call `shader.bind()` first to tell OpenGL to use that shader for rendering. Also, don't forget to call `object.destroy()` and `shader.destroy()` in the `destroy()` method of SamplePanel to clean up, and _voilà!_ Run your program and you will see a colored triangle in your program window.
