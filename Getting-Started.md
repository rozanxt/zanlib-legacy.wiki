### Initial setup

The first thing you have to do before using ZanLibrary is setting up your development environment. I recommend using [Eclipse](https://eclipse.org/) as the tutorials in this wiki will be based on it. Download the latest version of ZanLibrary and LWJGL either from this [repository](https://github.com/rozanxt/zanlib-legacy) or from the [official LWJGL website](http://www.lwjgl.org/download). For ZanLibrary, you only need the latest _zanlib-#.#.#.jar_ file located in the [release](https://github.com/rozanxt/zanlib-legacy/tree/main/LWJGL3/release) folder. I will serve an external link for this file soon, so you don't have to download the whole repository.

If you're using Eclipse, create a new Java project. Put the libraries into a folder in the project, for example _lib/zanlib_ and _lib/lwjgl_, then link them to the build path by right-clicking on the project directory (Properties -> Java Build Path -> Libraries -> Add JARs...) and selecting _lib/zanlib/zanlib-#.#.#.jar_ and _lib/lwjgl/jar/lwjgl.jar_. Next, edit the native library location of _lwjgl.jar_ and set its path to _lib/lwjgl/native_.

That's it! Now you can start using ZanLibrary. In this tutorial, we will create a basic program displaying a rotating triangle while explaining each of ZanLibrary's important calls.

### Creating a window

ZanLibrary consists of several modules, one of which is the core module based on a class called **CoreEngine**. Every program running ZanLibrary contains an instance of CoreEngine which is in charge of handling the window and game loop. Although LWJGL 3 supports multiple windows, ZanLibrary is currently only able to create one main window. This will be changed in future releases.

To start coding, create a Java class (which will be referred as _SampleCore_ in this tutorial) extending _zan.lib.core.CoreEngine_ and put the main method into it. There, create an instance of SampleCore and call `run()` on it afterwards.

    package zan.lib.sample;

    import zan.lib.core.CoreEngine;

    public class SampleCore extends CoreEngine {

        public static void main(String[] args) {
            SampleCore core = new SampleCore();
            core.run();
        }

    }

If you run the program as an application now, the application window will close immediately and you will see a message saying _"Error in 'CoreEngine': No panels set!"_ in your console. This was expected as you need to initialize your class with a panel first before running it. **Panels** are classes which extend the abstract _zan.lib.core.BasePanel_ class in the core module and therefore inherit the methods: `init()`, `destroy()`, `update(double time)` and `render(double ip)`. Those methods will be called by CoreEngine respectively.

Create another class extending BasePanel (referred as _SamplePanel_). Every subclass of BasePanel has to override the methods mentioned above. For this tutorial, add a field of the type SampleCore in the SamplePanel class.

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

Now, add `core.setPanel(new SamplePanel(core))` to the main method before `core.run()` and test your program. You will see a blank window if everything is working properly.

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

To render your VertexObject, simply call `object.render(shader)` in the `render(double ip)` method of SamplePanel. Make sure to call `shader.bind()` first to tell OpenGL to use that shader for rendering. Also, don't forget to call `object.destroy()` and `shader.destroy()` in the `destroy()` method of SamplePanel to clean up, and _voilà!_ Run your program and you will see a colored triangle in your application window.

### Object transformations

Now, we will head to object transformations. Without it, you won't see any of your game objects moving! In older OpenGL versions, one is able to transform objects by calling methods like `glTranslatef(float x, float y, float z)`, `glRotatef(float angle, float x, float y, float z)` or `glScalef(float x, float y, float z)`. This functionality is also included in the DefaultShader class.

Without explaining further (this will be outlined in another article), you can add this block of code prior to rendering your object.

    public void render(double ip) {
        shader.bind();

        shader.pushMatrix();
        shader.translate(0.2, 0.0, 0.0);
        shader.rotate(45.0, 0.0, 0.0, 1.0);
        shader.scale(0.8, 0.8, 1.0);
        shader.applyModelMatrix();
        object.render(shader);
        shader.popMatrix();

        shader.unbind();
    }

`translate(double x, double y, double z)` defines the displacement of your object from its original position, `rotate(double angle, double x, double y, double z)` rotates an object by the angle you specify in degree along the axis described by the following vector (in this case, the z-axis pointing towards the observer) and `scale(double x, double y, double z)` resizes an object by the factors specified. Note that changing the order of these methods will change the result of the transformation.

`pushMatrix()` appends a new matrix to the matrix stack in DefaultShader, copying the content of the previous matrix, while `popMatrix()` discards the current matrix and selects the previous one in the stack as current matrix. `applyModelView()` applies the current matrix configuration in the stack to the shader, so every object rendered after this method will be transformed according to the applied matrix. But again, those things will be outlined in another article. You may experiment with object transformations first before going to the next part of this tutorial.

### Timing and interpolation

ZanLibrary uses a **self-adjusting fixed timestep game loop** rather than one which calculates passed time between each update call and pass on a so-called delta value. _Fixed timestep_ means that the update method in your set panel will be called _x_ times per second; _x_ describing a fixed value you specify using `core.setTargetUPS(double ups)` which is 50.0 by default. _Self-adjusting_ means that in case of running too fast or falling behind, ZanLibrary will adjust the update call frequency, so that the game logic will still be consistent to the time.

So let's say we want to rotate our triangle exactly by 180° per second. Then all you have to do is defining a variable (referred as _tick_ in this tutorial) and adding 3.6 to it every time the update method is called.

    public void update(double time) {
        tick += 3.6;
    }

Note that the _time_ parameter is just the current time calculated since the start of your program. Usually, we won't need it in a fixed timestep game loop.

If you replace the angle value in your _rotate_ method with _tick_ and run the program, you will see a rotating triangle, just as promised at start. But if you're keen, you will notice that the movement of your triangle is a little bit jaggy. This is caused by the fact that the rotation only changes 50 times in a second. Our screen however renders the objects more frequently. To make the movement smooth, we could also interpolate the rotation between each update call. ZanLibrary's _zan.lib.util.Utility_ class has a simple method for this job.

    public void render(double ip) {
        shader.bind();

        double iTick = Utility.interpolateLinear(tick - 3.6, tick, ip);

        shader.pushMatrix();
        shader.translate(0.0, 0.0, 0.0);
        shader.rotate(iTick, 0.0, 0.0, 1.0);
        
        ...
    }

The first argument takes the previous value of your variable. Usually, you define another variable to store that previous value but as we know that our tick variable differs exactly by 3.6 between each update, we can just set it to _tick - 3.6_. The next argument clearly takes the current value of the variable to be interpolated. For the last argument we take the parameter given by CoreEngine. _ip_ describes the course of time between two updates, marking 0.0 as the time of the last update and 1.0 as the current one.

### Keyboard and mouse input

For the last part of this basic tutorial, I will make a short introduction into keyboard/mouse input and window commands. ZanLibrary has a class called _zan.lib.input.InputManager_ which handles every keyboard and mouse input given by the user, making it easy for you to integrate them into your game. All you need to do is writing a condition in the update method of your panel class with the following syntax:

    if (InputManager.isKeyPressed(InputManager.IM_KEY_A)) {
        // things to do if the user presses the A key
    }

Aside from that there are also methods like `isKeyReleased(int key)`, `isKeyDown(int key)`, `isMousePressed(int button)`, `isMouseEntered()`, etc. all of which you can look up in the ZanLibrary documentation along with the static final fields needed. You can also get the mouse position or movement by using `getMouseX()` and `getMouseDX()` respectively.

Finally, you can toggle fullscreen mode easily with the `core.toggleFullScreen()` method and terminate your program using `core.close()`. To demonstrate, add these lines of code to your panel's update method:

    if (InputManager.isKeyReleased(InputManager.IM_KEY_ESCAPE)) core.close();
    else if (InputManager.isKeyReleased(InputManager.IM_KEY_F11)) core.toggleFullScreen();

Also, as your game's screen size changes when switching into fullscreen mode, you have to adjust the viewport by adding this method to your panel:

    @Override
    public void onScreenResize(int width, int height) {
        shader.bindState();
        viewPort.setScreenSize(width, height);
        viewPort.setViewPort(0, 0, width, height);
        viewPort.showView();
        viewPort.projectView(shader);
    }

Run the program and test it out!

### Conclusion

Congratulations, you have made your first step into Java game programming using ZanLibrary! This tutorial provides a basic understanding on how to use ZanLibrary, however there are still many useful features explained in other articles. You can also find sample codes as well as the source code to this tutorial in the [sample](https://github.com/rozanxt/zanlib-legacy/tree/main/LWJGL3/src/zan/lib/sample) folder.

ZanLibrary is designed to be _simple_ and _easy-to-use_ rather than complete and solid. It is therefore directed at those who have basic Java programming knowledge and want to start creating a game without dealing with complicated stuff first. My intent is to motivate people to start programming games first, before explaining each of the aspects needed to create such a game.

Thank you for reading this tutorial!
