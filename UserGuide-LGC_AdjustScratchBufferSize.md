# ![Microchip Technology](images/mhgs.png) Expand to 4 files => Memory Management Guide (how to manage memory)
## Adjusting Scratch Buffer size

To update the display frame buffer, the Legato Graphics Library utilizes a scratch buffer.  Pixels updates are first drawn into the scratch buffer.  The scratch buffer is then copied into the frame buffer memory.

![Microchip Technology](images/lcug_scratch_buffer_arch.png)

On a screen update, the library tries its best to update the screen based on the size of the scratch buffer.  This means if the scratch buffer is smaller than the features in the screen, it may take multiple draw passes to complete.  On the display, it can catch the eye as unpleasant screen tearing.

By balancing the design of the screen and managing the scratch buffer size, draw tearing can be reduced and often eliminated.

The key to eliminate screen tearing is to identify the largest feature on the screen and allocate enough scratch buffer memory such that the library can update that feature in a single pass.

We can use the Legato Quickstart application design as an example.

The design is composed of the Microchip logo as an image widget (120x28 pixels)

![Microchip Technology](images/lcug_scratch_buffer_logo.png)

Three label widgets (65x40), (70x40), (180x40)

![Microchip Technology](images/lcug_scratch_buffer_label.png)

A button widget (160x74)

![Microchip Technology](images/lcug_scratch_buffer_button.png)

And another image widget for the MPLAB Harmony Graphics Suite logo (180x169)

![Microchip Technology](images/lcug_scratch_buffer_image.png)

The MHGS logo image widget is the largest feature.  For a design with color format RGB565 (16 bits per pixel, a recommended scratch buffer size would be 180 x 169 x 2 = 60840 bytes.

However, depending on how frequent the feature is updated, the scratch buffer may not have to be sized to the largest feature.  In the case of the Legato Quickstart design, the button image is the one that is updated most often and gets the most visual attention, while the MHGS logo is only updated on screen draw.  Therefore, a scratch buffer size of 160 x 74 x 2 = 23680 bytes may be enough.

On the other hand, if there are free memory available in the system, for the best draw performance, it is ideal to allocate the remainder available memory for the scratch buffer.

Note that a scratch buffer can be as large a single frame buffer.  The design would essentially be a double buffer configuration.

The scratch buffer size can be adjusted under Project **Settings->Renderer**.

![Microchip Technology](images/lcug_scratch_buffer_renderer.png)

## Allocating for the Fixed Pool and Variable Heap

The Legato Graphics Library owns and manages its own memory pool.  The memory pool is split into Fixed Pool and Variable Heap.

Note that Fixed Pool and Variable Heap are used by the Legato Graphics Library only.  They are in-addition to and are not connected to the general application heap.  Those are managed from within the MHC or in the MPLABX project.
Fixed Pool is a pool of micro buffers used by the Legato Graphics library for various runtime operations such as widget properties, pixel draw, palette color look-up and RLE decompression.  The micro buffers are allocated and freed as needed.

The total size of the Fixed Pool is shown in the Memory section of the Project Settings window.  The defaults shown were derived based on testing of various Legato demo graphics applications.

Variable Heap is single, often larger, memory pool.  The primary use is for operations requiring large dynamic memory operations such as JPEG and PNG decoding. If the design does not utilize JPEGs and/or PNGs, the Variable Heap is likely not used and can be set to zero.

Best Fit mode is a feature to help with the reduction of memory fragmentation within the Variable Heap.  When Best Fit mode enabled, the Legato memory allocator will iterate over every free block record to try and find the block that will best fit the requested allocation size.  When disabled, the allocator defaults to “First Fit” and will return the first memory block that fits.

To reduce memory fragmentation, the Legato Graphics Library will prioritize drawing memory from the Fixed Pool, with the Variable Heap serving as a fallback.

Both can be configured under Project **Settings->Memory**.

![Microchip Technology](images/lcug_scratch_buffer_memory.png)

These settings are generated into legato_config.h and are used in legato_memory.c.

![Microchip Technology](images/lcug_scratch_buffer_memory_file.png)


By default, for performance, the memory in both the Fixed Pool and Variable Heap are not zero-ed.  Widget using dirty recycled memory can sometimes lead to unexpected behavior after screen transitions.  Setting Zerorize Allocation can be an option to address this.  

The Debug Allocator setting is available as an option for to debug graphics memory allocation.  When enabled, memory allocation information is added to the generated code, which can then be routed to external console.

## Managing Memory for JPEG Decoding

The runtime JPEG decoder utilizes a single 16 x 16, 24-bit RGB888 (768 bytes) sample buffer to decode an image, regardless of the resolution of the full image.  This memory is larger than the largest micro buffer in the Fixed Pool.  The Legato memory allocator will draw from the Variable Heap during runtime.

If JPEG decoding is required, make sure the Variable Heap has at least this amount of memory configured.

During runtime, if the Legato Graphics Library fails to allocate memory for the JPEG decoder, the JPEG decoding operation would be halt.  It will proceed to render the remainder of the UI design without the JPEG image.

## Managing Memory for PNG Decoding

PNG should only be used in applications that fits the following criteria:

1.	Color space RGBA8888
2.	Requires transparency for revealing details underneath the image

Runtime PNG decoding is memory intensive.  It is recommended for MCUs/MPUs with megabytes of volatile memory available.

This memory is larger than the largest micro buffer in the Fixed Pool.  The Legato memory allocator will draw from the Variable Heap during runtime.  

During runtime, if the Legato Graphics Library fails to allocate memory for the PNG decoder, the PNG decoding operation would be halt.  It will proceed to render the remainder of the UI design without the PNG image.

The memory requirement can vary depending on resolution of the image.  For example, to decode a 40x40 32-bit RGBA PNG image, requires upwards of 26 kilobytes set in Variable Heap.  A 480x320 32-bit RGBA PNG image requires 1 megabyte of Variable Heap memory.

Here are some conditions to consider:

1.	The runtime PNG decoder allocates multiple sample buffers for each image.  These buffers must be drawn from the Variable Heap.  They are allocated and freed during the decoding operation.
2.	Depending on how these buffers fit in the Variable Heap, the Variable Heap can become fragmented.
3.	Memory allocation can fail if the Variable Heap memory becomes overly fragmented.
To reduce the risk of memory fragmentation it is important to set Best Fit mode for the Variable Heap. Budgeting a surplus in the Variable Heap memory settings will help also.
The amount needed is not straightforward to determine and may require some trial and error.

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues).