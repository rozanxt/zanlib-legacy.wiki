This wiki page provides a complete documentation for the core module of ZanLibrary.

### CoreEngine class

The core class of ZanLibrary, in charge of handling the window, game loop and panels. Every program using ZanLibrary should define a class extending CoreEngine which is then run in the main method. ZanLibrary uses a panel system where the content of the program depends on the panel currently linked to CoreEngine. Panels are subclasses of the abstract class _BasePanel_ (see below). Before running CoreEngine, make sure you specify an initial panel to CoreEngine using the `setPanel(BasePanel panel)` method.

#### Methods

`void run()`

##### Setters

`void setPanel(BasePanel panel)`

`void setTitle(String title)`

`void setWindowPos(int windowX, int windowY)`

`void setScreenSize(int width, int height)`

`void setFullScreen(boolean fullscreen)`

`void toggleFullScreen()`

`void setScreenCrop(boolean screencrop)`

`void toggleScreenCrop()`

`void setVSync(boolean vsync)`

`void toggleVSync()`

`void setVisible(boolean visible)`

`void toggleVisible()`

`void setMinimize(boolean minimize)`

`void toggleMinimize()`

`void setFocus(boolean focus)`

`void toggleFocus()`

`void setResizable(boolean resizable)`

`void toggleResizable()`

`void setDecorated(boolean decorated)`

`void toggleDecorated()`

`void setFloating(boolean floating)`

`void toggleFloating()`

`void setAutoMinimize(boolean autominimize)`

`void toggleAutoMinimize()`

##### Timing methods

`void setSleepMode(int mode)`
One of: `CoreEngine.SM_NONE`, `CoreEngine.SM_IDLE`, `CoreEngine.SM_TARGET`

`void setTargetFPS(double fps)`

`void setTargetUPS(double ups)`

`void setSleepDuration(int duration)`
Default value: 2

`void setMaxFrameSkip(int mfs)`
Default value: 5

##### Callback methods

`void onInit()`

`void onDestroy()`

`void onKey(int key, int state, int mods, int scancode)`

`void onChar(char ch)`

`void onMouseButton(int button, int state, int mods)`

`void onMouseMove(double mouseX, double mouseY)`

`void onMouseScroll(double scrollX, double scrollY)`

`void onMouseEnter(boolean mouseEnter)`

`void onWindowClose()`

`void onWindowRefresh()`

`void onWindowResize(int width, int height)`

`void onScreenResize(int width, int height)`

`void onWindowMove(int windowX, int windowY)`

`void onWindowMinimize(boolean minimize)`

`void onWindowFocus(boolean focus)`

##### Getters

`long getWindow()`

`boolean isInitialized()`

`BasePanel getPanel()`

`String getTitle()`

`int getWindowX()`

`int getWindowY()`

`int getWindowWidth()`

`int getWindowHeight()`

`double getWindowRatio()`

`int getMonitorWidth()`

`int getMonitorHeight()`

`double getMonitorRatio()`

`int getScreenWidth()`

`int getScreenHeight()`

`double getScreenRatio()`

`boolean isFullScreen()`

`boolean isScreenCrop()`

`boolean isVSync()`

`boolean isVisible()`

`boolean isMinimized()`

`boolean isFocused()`

`boolean isResizable()`

`boolean isDecorated()`

`boolean isFloating()`

`boolean isAutoMinimize()`

`double getTime()`

`long getTime()`

`long getTicks()`

`double getFPS()`

`double getTargetFPS()`

`double getDeltaFPS()`

`double getTargetUPS()`

`double getDeltaUPS()`

`int getSleepMode()`
One of: `CoreEngine.SM_NONE`, `CoreEngine.SM_IDLE`, `CoreEngine.SM_TARGET`

`int getSleepDuration()`

`int getMaxFrameSkip()`

### BasePanel class

BasePanel provides a framework for the panels used in CoreEngine (see above).

#### Methods

##### Abstract methods (to be overridden)

`void init()`

`void destroy()`

`void update(double time)`

`void render(double ip)`

##### Callback methods

`BasePanel changePanel()`

`void onKey(int key, int state, int mods, int scancode)`

`void onChar(char ch)`

`void onMouseButton(int button, int state, int mods)`

`void onMouseMove(double mouseX, double mouseY)`

`void onMouseScroll(double scrollX, double scrollY)`

`void onMouseEnter(boolean mouseEnter)`

`void onWindowClose()`

`void onWindowRefresh()`

`void onWindowResize(int width, int height)`

`void onScreenResize(int width, int height)`

`void onWindowMove(int windowX, int windowY)`

`void onWindowMinimize(boolean minimize)`

`void onWindowFocus(boolean focus)`
