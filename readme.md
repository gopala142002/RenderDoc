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
    ![How to launch the application?](SS/ss1.png)


3. **Capture a Frame**
    - After launching, click the **Capture Frame Immediately** option.
    - Then, select a frame from Captures Collected.
    ![How to capture a frame?](SS/ss2.png)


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


        ![Pipeline stages for draw call (glDrawArrays(36))](SS/ss3.png)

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

        ![VS Input and VS output](SS/ss4.png)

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

        ![Final rendered output of a draw call.](SS/ss5.png)


## Debugging with RenderDoc

“We originally had a working OpenGL program, but after introducing a small change, the rendering output became incorrect.
Upon launching the application, the visual result is clearly broken, as shown in the screenshot below.
We will now use RenderDoc to inspect the frame and identify the exact cause of the bug.”

![Broken Output](SS/ss6.png)

From the buffer initialization code, we observe that the VBO stores 36 vec4 positions followed immediately by 36 vec4 colors, giving a total of 72 entries.
This is done using glBufferSubData, where the position data is written at offset 0 and the color data is written at offset sizeof(v_positions).

In RenderDoc, this memory layout is confirmed by inspecting the bound buffer in the Buffers panel.
Clicking Go reveals that the first 36 entries correspond to vertex coordinates, while the next 36 entries correspond to color values, exactly matching the CPU-side data layout.

The buffer contents are shown in the screenshot below:
![Buffer Data](SS/ss8.png)

At this point, the raw buffer data itself looks correct, so the problem is not in how the vertex data is generated or uploaded. Since we are clearly providing the correct input data to the GPU, the next thing to verify is how this data is being interpreted by the vertex shader.

To do that, we inspect the Vertex Attribute Formats section in RenderDoc. Here, we can see the actual formats and buffer bindings being used for the two vertex attributes:

vPosition (vertex coordinates)

vColor (vertex colors)

By checking this panel, we can confirm whether the attributes are reading from the correct buffer slot, with the correct offset and stride, or whether both attributes are mistakenly reading from the same region of the buffer.

The screenshot below shows the Vertex Attribute Formats panel from RenderDoc for the selected draw call. This view lists the buffer slot, format, stride, and offset used for each vertex attribute. By inspecting these values for vPosition and vColor, we can verify whether each attribute is sourcing data from the correct region of the vertex buffer.
![VS input](SS/ss9.png)

From the screenshot, we can clearly identify the root cause of the broken output.
Both vertex attributes vPosition and vColor are bound to the same buffer slot and the same offset (0).

However, in our VBO layout, the first half of the buffer contains vertex positions, and the second half contains vertex colors.
By using an offset of 0 for both attributes, the GPU ends up reading position data as color data for vColor.

As a result, the vertex shader receives incorrect color values, which leads to the distorted and unexpected visual output seen earlier.

![code image](SS/ss10.png)

So, from the above screenshot, can we guess what the correct BUFFER_OFFSET for vColor should be?

Yes — it should be "sizeof(v_positions)", because the color data is stored immediately after the position data in the VBO.
Currently, both vPosition and vColor are reading from offset 0, which causes the color attribute to fetch vertex position data instead of actual color values.

In other words, vColor must start reading from the second half of the buffer, not from the beginning.
This explains why the output was breaking.

Now, after making the fix, we verify whether the output is rendered correctly.

We recompile and rerun the application after setting the correct buffer offset for vColor.
Upon inspection in RenderDoc, vColor is now bound to the correct offset in the vertex buffer, and the Vertex Attribute Formats panel reflects this corrected state.

The rendered output is now correct, as shown in the screenshot below, confirming that the bug has been successfully fixed.

![Final output](SS/ss11.png)

---

## Conclusion

Using RenderDoc, we were able to systematically debug the rendering issue by inspecting the vertex buffer contents and the vertex attribute bindings. Although the buffer data itself was correct, the Vertex Attribute Formats panel revealed that both `vPosition` and `vColor` were incorrectly bound to the same offset.

By correcting the buffer offset for `vColor` to `sizeof(v_positions)`, we ensured that each attribute read from the appropriate region of the VBO. After applying this fix and verifying it in RenderDoc, the cube rendered correctly again.

This demonstrates how RenderDoc can be used as a powerful tool to diagnose subtle GPU pipeline bugs that are difficult to catch through code inspection alone.
