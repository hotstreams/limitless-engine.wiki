## This page describes core OpenGL RAII wrapper classes that provide basic functionality.

* ### ContextInitializer
***

1. Initializes GLFW&GLEW on first Context creation
2. Stores hardware GPU limitations (extension list, shader limits)
3. Terminates GLFW if there're no contexts anymore
   
####  `static void printExtensions() noexcept;` 
> Writes supported extensions to **extensions.txt** file. 

####  `static bool isExtensionSupported(std::string_view name) noexcept;`
> Checks if **name** extension's supported.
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


* ### ContextEventObserver

