# 🎯 RenderDoc Tutorial
RenderDoc is an open-source graphics debugger and frame-capture tool used to inspect and analyze GPU rendering in real-time applications.

It allows developers to:

- Capture a single rendered frame from a running application (Direct3D, Vulkan, OpenGL, etc.).

- Inspect the complete rendering pipeline for that frame including draw calls, shaders, textures, buffers, and pipeline states.


## Download and Installation

You can download renderdoc from its official [website](https://renderdoc.org/).
- Choose the installer for your operating system.
- Run the installer and follow on-screen instructions.
- Once installed , launch **RenderDoc** from your application menu or desktop shortcut.


## How to use RenderDoc

This section demonstrates how to capture and analyze a frame from the **ColorCube** example (Tutorial_02 from [GitHub link](github.com/paragchaudhuri/cs475-tutorials)) using RenderDoc.

Follow this steps to capture and analyze a frame:
1. **Open RenderDoc**
    - Open RenderDoc from your application menu or desktop shortcut.

2. **Launch Application**
    - Set **Executable path**
    - Set **Working Directory**
    - Click **Launch**
    ![How to launch the application?](ss1.png)


3. **Capture a Frame**
    - After launching, click the **Capture Frame Immediately** option.
    - Then, select a frame from Captures Collected.
    ![How to capture a frame?](ss2.png)


4. **Analyze the Frame**

    **Inspecting Draw Calls and Pipeline Stages**

    In RenderDoc, each draw call represents a single GPU command that processes vertex data to generate fragments and write pixels to the framebuffer. To analyze rendering, we select a draw call from the Event Browser.

    Once selected, we can explore the pipeline stages:
    - Vertex Input - shows the vertex buffers (Positions , colors) used for this draw call.
    - Vertex Shader(**VS**) - transforms vertices and passes attributes to next stage.
    - Rasterizer - assembles triangles from vertices and generate fragments.
    - Fragment Shader(**FS**) - computes the final color for each fragment.
    - Framebffer(**FB**) - stores the final image in the video memory(VRAM).



    **4.1)Pipeline States for DrawCall** (glDrawArrays(36))


    - **Vertex Input**

        The VBO contains slots (or attribute arrays) for vertex data. In our case:

        - The first slot holds vertex positions (vPosition)

        - The second slot holds vertex colors (vColor)

        - Each slot corresponds to an attribute in the vertex shader, so the GPU knows which data to use for positions, colors, etc.

        - In RenderDoc, when you click “Go” , You’ll be able to inspect the actual data inside your vertex buffers.


        ![Pipeline stages for draw call (glDrawArrays(36))](ss3.png)

    - **Vertex Shader(VS)**

        In this stage , the GPU processes each vertex individually.

        - Input : The vertex shader takes attributes like vPosition and vColor from the vertex buffer.

        - Processing : it applies transformations using the **model-view-projection(MVP)** matrix to convert vertex positions to clip-space.

        - Output : The shader produces the transformed position for the rasterizer (gl_Position).

        **How to explore this in RenderDoc**

        - **VS Tab-> View** : Shows the vertex shader code.  

        - **Mesh Viewer -> VS Input / VS Output** :

            - VS Input : The raw data fed into the shader from the VBO (Positions and colors.)

            - VS output : The transformed positions and any per-vertex outputs produced by the shader.

        ![VS Input and VS output](ss4.png)

    - **Rasterizer**

        - The rasterizer converts triangles into fragments (potential pixels) for the screen. 
        
        - It takes the transformed vertices from the Vertex Shader, determines which pixels each triangle covers, and interpolates per-vertex data such as color across the triangle. 
        
        - The output of this stage is a set of fragments, each carrying interpolated attributes, ready to be processed by the Fragment Shader.

        - In RenderDoc, the Rasterizer tab allows you to inspect the triangles, their coverage, and how vertex outputs are interpolated to fragments.


    - **Fragment Shader(FS)**

        - The fragment shader runs for every fragment produced by the rasterizer. 

        - It takes interpolated per-vertex data (like color or texture coordinates) and computes the final color of each pixel. 

        - In RenderDoc, the FS tab shows the shader code and the inputs/outputs that define the final pixel color.

    - **Framebuffer(FB)**

        - The framebuffer stores the final image produced by the GPU. 

        - It collects the outputs of the fragment shader, applies depth/stencil tests and blending, and writes the results into color and depth buffers in video memory. 

        - In RenderDoc, the framebuffer tab and texture viewer allow you to inspect the final rendered output of a draw call.

        ![Final rendered output of a draw call.](ss5.png)