# This page describes core OpenGL RAII wrapper classes that provide basic functionality.

## Classes
* [ContextInitializer](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#ContextInitializer)
* [ContextState](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#ContextState)
* [ContextEventObserver](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#ContextEventObserver)
* [Shader](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#Shader)
* [ShaderCompiler] (https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#ShaderCompiler)
* [Buffer](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#Buffer)
* [VertexArray](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#VertexArray)
* [Texture](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#Texture)
* [Framebuffer](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#Framebuffer)
* [Uniform](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#Uniform)
* [ShaderProgram](https://github.com/hotstreams/graphics-engine/wiki/Engine-Core#ShaderProgram)
***

* ### ContextInitializer
***

1. Initializes GLFW&GLEW on first Context creation
2. Stores hardware GPU limitations (extension list, shader limits)
3. Terminates GLFW if there are no contexts anymore
   
####  `static void printExtensions() noexcept;` 
> Writes supported extensions to **extensions.txt** file. 

####  `static bool isExtensionSupported(std::string_view name) noexcept;`
> Checks if **name** extension is supported.
* ### ContextState
***

Holds every created context and its state to reduce number of state changes.

#### `static bool hasState(GLFWwindow* window) noexcept;`
#### `static ContextState* getState(GLFWwindow* window) noexcept;`
> Allows to get ContextState* dependent on **current thread** by using with glfwGetCurrentContext().
    
#### `void setViewPort(glm::uvec2 viewport_size) noexcept;`
> Set the viewport.
#### `void clearColor(const glm::vec4& color) noexcept;`
> Specify clear values for the color buffers.
#### `void clear(Clear bits) noexcept;`
> Clear buffers to preset values.
#### `void disable(GLenum func) noexcept;`
#### `void enable(GLenum func) noexcept;`
> Enable or disable server-side GL capabilities.
#### `void setDepthFunc(DepthFunc func) noexcept;`
> Specify the value used for depth buffer comparisons.
#### `void setDepthMask(GLboolean mask) noexcept;`
> Enable or disable writing into the depth buffer.
#### `void setCullFace(CullFace mode) noexcept;`
> Specify whether front- or back-facing facets can be culled.
#### `void setFrontFace(FrontFace mode) noexcept;`
> Define front- and back-facing polygons.
#### `void setPolygonMode(FrontFace face, PolygonMode mode) noexcept;`
> Select a polygon rasterization mode.
* ### Context

***

Creates a window and its associated context.

Window hints:
* Resizable - specifies whether the windowed mode window will be resizable by the user.
* Visible   - specifies whether the windowed mode window will be initially visible.
* Decorated - specifies whether the windowed mode window will have window decorations.
* Focused   - specifies whether the windowed mode window will be given input focus when created.
* AutoIconify - specifies whether the full screen window will automatically iconify and restore the previous video mode on input focus loss.
* Maximized - specifies whether the windowed mode window will be maximized when created.
* Samples - specifies the desired number of samples to use for multisampling.

#### `Context(std::string_view title, glm::uvec2 size, const WindowHints& hints = WindowHints{});`
> Constructs window with specified window title, window size and hints described above.
#### `Context(std::string_view title, glm::uvec2 size, const Context& shared, const WindowHints& hints = WindowHints{});`
> Constructs window with shared context resources. Used by threaded asset loader.

#### `void makeCurrent() const noexcept;`
> Makes the context current for the current thread.
#### `void swapBuffers() const noexcept;`
> Swaps the front and back buffers.
#### `void pollEvents() const noexcept;`
> Processes event queue events.


#### `void setSwapInterval(GLuint interval) const noexcept;`
> Sets the swap interval.
#### `void setWindowShouldClose(bool value) const noexcept;`
> Sets the close flag of the specified window.
#### `void setWindowIcon(GLFWimage icon) const noexcept;`
> Sets the icon for the specified window.
#### `void setCursorMode(CursorMode mode) const noexcept;`
> Sets the cursor mode.
#### `void setCursor(GLFWimage cursor) const;`
> Sets the cursor icon.
#### `void setWindowSize(glm::uvec2 size) noexcept;`
> Resizes the window.
#### `void setAspectRatio(glm::uvec2 ratio) noexcept;`
> Sets the aspect ratio.
#### `void setFullscreen(bool value) noexcept;`
> Sets fullscreen.
#### `void setWindowPos(glm::uvec2 pos) const noexcept;`
> Sets window position.
#### `bool shouldClose() const noexcept;`
> Returns close flag of the window.

#### `void iconify() const noexcept;`
#### `void restore() const noexcept;`
> Iconifies/Restores the window.
#### `void hide() const noexcept;`
#### `void show() const noexcept;`
> Hides/Shows the window.
#### `void focus() const noexcept;`
> Makes window focused.

#### `glm::uvec2 getSize() const noexcept;`
#### `glm::vec2 getCursorPos() const noexcept;`
#### `bool isFocused() const noexcept;`
> Returns specified window parameters.

* ### ContextEventObserver
***


Creates a context with window event observers.

Available event observers: 
* FramebufferObserver
* MouseClickObserver
* MouseMoveObserver
* KeyObserver
* ScrollObserver

#### `void registerObserver(Observer* obs);`
> Registers the observer to window.
#### `void unregisterObserver(Observer* obs);`
> Removes the observer from window observers.

#### `InputState getKey(int key) const noexcept;`
#### `bool isPressed(int key) const noexcept;`
> Allows to get InputState for specified key.

#### MouseButton: Left, Right, Middle;
#### InputState: Released, Pressed, Repeat;
#### Modifier: Shift, Control, Alt, Super, CapsLock, NumLock;

* ### Shader
***

Class that manages GLSL code of specified shader type.

Supports include directive in GLSL file. Usage: **#include "filename"** - includes text of _filename_ file in shaders directory.

#### `Shader(fs::path path, Type type);`
> Loads GLSL code at specified path and manipulates this. Throws **shader_file_not_found** exception if no such file exists.
Replaces:
* **GraphicsEngine::GLSL_VERSION** to version specified in ContextInitializer class.
* **GraphicsEngine::Extensions** to supported and used extensions for rendering.
* **All include directives**

#### `const auto& getId() const noexcept;`
> Returns its shader id.

#### `void replaceKey(const std::string& key, const std::string& value) noexcept;`
> Replaces all entries of **key** with **value** in shader code.

#### `void compile() const;`
> Compiles shader. If there are any errors occured, throws **shader_compilation_error** exception and outputs log&sourcecode to _shader_compilation_error _file.

* ### ShaderCompiler
***

Compiles and links shader program from specifed shaders.

#### `ShaderCompiler& operator<<(Shader&& shader) noexcept;`
> Specifies shader that should be linked to program. Takes ownership of the shader.

#### `std::shared_ptr<ShaderProgram> compile();` 
> Attaches shaders and links program. Returns shared pointer to ShaderProgram. Throws **shader_linking_error** on linking errors.

#### `std::shared_ptr<ShaderProgram> compile(const fs::path& path, const ShaderAction& actions = ShaderAction{});`
> Tries to build a whole shader program from specified path. Searches each shader type from specified file extensions described below:
* ".vs" vertex shader
* ".tcs" tesselation control shader
* ".tes" tesselation evaluation shader
* ".gs" geometry shader
* ".fs" fragment shader
* ".cs" compute shader

>In addition may execute required **ShaderAction**s on each found shader. **ShaderAction** is `std::function<void(Shader&)>`.
