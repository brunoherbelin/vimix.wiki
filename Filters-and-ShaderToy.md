# Clone and filter a source

![manual_clonefilter_0](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_clonefilter_0.png)
![manual_clonefilter_1](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_clonefilter_1.png)
![manual_clonefilter_2](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_clonefilter_2.png)

# Available filters

All filters are performed in real-time on GPU at every frame (e.g., at 60 FPS).

Depending on your hardware (graphics card in your computer), performance can be highly impacted by filtering (cause low FPS). 

The main factors impacting performance are:
* resolution of the image (high resolution images are slow to process)
* two-pass filters are slower than single-pass filters
* larger values of parameters (e.g., radius, iterations, etc.) means higher GPU usage

## Delay

Add a delay between time of input (original source) and output (rendering of clone). 
> Delay: can be up to 2 seconds (120 frames).
>
> /!\ Hardware limitation of delay can be caused by limited RAM available in your graphics card: vimix will report a warning and limit the delay if the GPU does not have enough RAM to buffer the images.

![manual_filter_delay](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_delay.png)

## Resample

Change the resolution of the input (original source) to a larger or smaller output (rendering of clone).

**`Double resolution` Extend resolution and apply pixel interpolation with [Catmull-rom](https://www.decarpentier.nl/2d-catmull-rom-in-4-samples) technique (single-pass)**

**`Half resolution` Reduce resolution and apply optimized lowpass 2X downsampling filter (single-pass)**

**`Quarter resolution` Iterate Half resolution on the half resolution (two-pass)**

Example of quarter-resolution resampling:
![manual_filter_downsample](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_downsample.png)

## Blur

**`Gaussian` Adjustable [Gaussian](https://en.wikipedia.org/wiki/Gaussian_blur) filter (two-pass)**
> Radius: change the size of the Gaussian kernel (1.0 means half image height)
>
> /!\ Large radius highly impacts GPU usage

![manual_filter_blur_gaussian](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_blur_gaussian.png)

**`Scattered` Hashed blur (random dispatch of pixels inside an area) (single-pass)**  
> Radius: change the size of the hashing area (1.0 means half image height)
>
> Iterations: from 0.0 (1 iteration) to 1.0 (30 iterations) for extra shuffling of scattered pixels

![manual_filter_blur_scattered](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_blur_scattered.png)

**`Opening` Scattered blur with morphological operator [Opening](https://en.wikipedia.org/wiki/Opening_(morphology))  (two-pass)** 
> Radius: change the size of the circular structuring element (1.0 means half image height)

![manual_filter_blur_opening](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_blur_opening.png)

**`Closing` Scattered blur with morphological operator [Closing](https://en.wikipedia.org/wiki/Closing_(morphology))  (two-pass)**
> Radius: change the size of the circular structuring element (1.0 means half image height)

![manual_filter_blur_closing](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_blur_closing.png)

**`Fast` Speed-optimized [5 x 5] non-configurable Gaussian blur (single-pass)**

![manual_filter_blur_fast](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_blur_fast.png)

## Sharpen

**`Unsharp mask` Sharpen image with [unsharp masking](https://en.wikipedia.org/wiki/Unsharp_masking) technique (two-pass)**
> Amount: affects the size and intensity of the effect (how much to enhance the difference between the image and a blurred version).

![manual_filter_sharpen_unsharpmask](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_sharpen_unsharpmask.png)

**`Convolution` Apply a [3 x 3] [convolution kernel](https://en.wikipedia.org/wiki/Kernel_(image_processing)) (single-pass)**
> Amount: affects the blending of sharpen image (how much to multiply image color with sharpen filter)

![manual_filter_sharpen_convolution](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_sharpen_convolution.png)

**`Edge` Strengthen the contrast at the edges (detected by Laplacian)  (single-pass)**
> Amount: affects the contrast enhancement (how much to add contrast, i.e., black at the edges in the image)

![manual_filter_sharpen_edge](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_sharpen_edge.png)

**`Black hat`  Adds the difference between the closing of the input image and input image  (two-pass)**
> Radius: Size of the circular morphological operator (0.0 for [3x3] and 1.0 for [10x10] pixels)

![manual_filter_sharpen_blackhat](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_sharpen_blackhat.png)

**`White hat`  Add the difference between input image and Opening of the image (Top hat) (two-pass)**
> Radius: Size of the circular morphological operator (0.0 for [3x3] and 1.0 for [10x10] pixels)

![manual_filter_sharpen_whitehat](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_sharpen_whitehat.png)

## Smooth and noise

**`Bilateral` Convolution filter [7x7] kernel with bilinear smoothing (single-pass)**
> Factor: percent of intensity of effect (1.0 is 100%)

![manual_filter_smooth_bilateral](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_bilateral.png)

**`Kuwahara` Apply [Kuwahara filter](https://en.wikipedia.org/wiki/Kuwahara_filter) to apply smoothing while preserving edge**
> Radius: size of the kuwahara kernel (1.0 for 10 pixels radius); produces a 'paint' effect with large radius.

![manual_filter_smooth_kuwahara](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_kuwahara.png)

**`Opening`  Performs a morphological [opening](https://en.wikipedia.org/wiki/Opening_(morphology)) (two-pass)**
> Radius: size of the circular structuring element (1.0 for 10 pixels diameter)

![manual_filter_smooth_opening](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_opening.png)

**`Closing` Performs a morphological [closing](https://en.wikipedia.org/wiki/Opening_(morphology)) (two-pass)**
> Radius: size of the circular structuring element (1.0 for 10 pixels diameter)

![manual_filter_smooth_closing](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_closing.png)

**`Erosion` Performs a morphological [erosion](https://en.wikipedia.org/wiki/Erosion_(morphology)) (single-pass)**
> Radius: size of the circular structuring element (1.0 for 10 pixels diameter)

![manual_filter_smooth_erosion](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_erosion.png)

**`Dilation` Performs a morphological [dilation](https://en.wikipedia.org/wiki/Dilation_(morphology)) (single-pass)**
> Radius: size of the circular structuring element (1.0 for 10 pixels diameter)

![manual_filter_smooth_dilation](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_dilation.png)

**`Remove noise` Use a specific [smart denoising](https://github.com/BrutPitt/glslSmartDeNoise/) technique**
> Threshold: affects the amount of denoising.

![manual_filter_smooth_removenoise](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_removenoise.png)

**`Add noise`  Blends a dynamic pixel noise based on luminance (single-pass)**
> Amount: affects the amount of noise to add

![manual_filter_smooth_add_noise](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_add_noise.png)

**`Add grain` Blends a dynamic 'film grain' like color noise (single-pass)**
> Amount: affects the amount of grain to add

![manual_filter_smooth_add_grain](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_smooth_add_grain.png)

## Edge

**`Sobel` Convolution filter with [Sobel](https://en.wikipedia.org/wiki/Sobel_operator) operator (single-pass, 2 masks)**
> Factor: Affects the luminance / contrast of the effect.

![manual_filter_edge_sobel](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_edge_sobel.png)

**`Freichen` Convolution filter with [Frei-Chen](https://www.rastergrid.com/blog/2011/01/frei-chen-edge-detector/) operator (single-pass, 9 masks)**
> Factor: Affects the luminance / contrast of the effect.

![manual_filter_edge_freichen](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_edge_freichen.png)

**`Threshold` [Scharr filter](https://en.wikipedia.org/wiki/Sobel_operator#Alternative_operators) on a pre-smoothed image (two-pass)**
> Threshold: Affects the level of edge detection for producing black vs. white pixels.

![manual_filter_edge_thresholding](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_edge_thresholding.png)

**`Contour` Subtract the luminance of the blurred image to the sharpened image (two-pass)**
> Amount: controls the radius of blurring (max 10% of image height).

![manual_filter_edge_contour](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_edge_contour.png)

## Alpha

**`Chromakey` Make pixels transparent based on their color [Hue](https://en.wikipedia.org/wiki/Hue) (also called [green screen](https://en.wikipedia.org/wiki/Chroma_key))**
> Threshold: level of discrimination between the pixel color and the key color.
>
> Tolerance: how much to attenuate the key color (e.g., make borders less green)
>
> Color: RGB of the color to consider transparent (e.g., green)

![manual_filter_alpha_chromakey](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_alpha_chromakey.png)

**`Lumakey` Make pixels transparent based on their color [Luma](https://en.wikipedia.org/wiki/Luma_(video))**
> Threshold: level of discrimination between the pixel and black.
>
> Tolerance: how much to attenuate black background

![manual_filter_alpha_lumakey](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_alpha_lumakey.png)

**`Fill transparency` Make transparent pixels opaque**
> Color: RGB of to blend using alpha (transparency) of the pixel (i.e., replace transparent by an opaque color background).

![manual_filter_alpha_fill](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_alpha_fill.png)

# Custom filter with [ShaderToy](https://www.shadertoy.com/) GLSL coding

Select 'Custom shader' in the Clone panel, and Open the editor:
![manual_shadertoy_0](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_shadertoy_0.png)

Enter your code and clic 'Build' to recompile the shader:
![manual_shadertoy_1](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_shadertoy_1.png)

**ShaderToy compatibility**

Only single-pass ShaderToy effects are supported (i.e., only one tab in ShaderToy).

The following shader inputs are compatible with vimix:

    vec3      iResolution;           // viewport resolution (in pixels)
    float     iTime;                 // shader playback time (in seconds)
    float     iTimeDelta;            // render time (in seconds)
    int       iFrame;                // shader playback frame
    vec3      iChannelResolution[2]; // input channels resolution (in pixels)
    sampler2D iChannel0;             // input channel 0 (texture).
    sampler2D iChannel1;             // input channel 1 (texture).
    vec4      iDate;                 // (year, month, day, time in seconds)
    vec4      iMouse;                // simulate mouse input with sliders

**Declare a uniform variable**

In the ShaderEditor, if a variable is declared as a GLSL `uniform`, it becomes accessible from vimix source panel and [from OSC](https://github.com/brunoherbelin/vimix/wiki/Open-Sound-Control-API#attributes-to-control-different-types-of-sources).

Example:

     uniform float pix = 0.7;

https://github.com/brunoherbelin/vimix/assets/60393189/c835972f-86f0-4dac-b5dc-196a00ca9aa5



**Example to create a source with code generating graphics:**


1. Create a source with appropriate resolution and clone it;
![manual_shadertoy_2](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_shadertoy_2.png)

2. Open the Shader code editor
![manual_shadertoy_3](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_shadertoy_3.png)

3. Go to [a ShaderToy filter page](https://www.shadertoy.com/view/fdGBz3) and copy the code:
![manual_shadertoy_5](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_shadertoy_5.png)

4. Back in the shader editor of vimix, paste the code and hit 'Build' :
![manual_shadertoy_4](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_shadertoy_4.png)


# Chain multiple filters

Cloning a clone source allows applying a second level of filter on top of the first filtered clone. 
No limitation in the number of clones or the combination of filters.

![manual_filter_chain_0](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_chain_0.png)
![manual_filter_chain_1](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_chain_1.png)
![manual_filter_chain_2](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_chain_2.png)
![manual_filter_chain_3](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_chain_3.png)
![manual_filter_chain_4](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_chain_4.png)
![manual_filter_chain_5](https://github.com/brunoherbelin/vimix/blob/22653d5367e296f977c75e3717cb5e9065c6e09f/docs/images/manual_filter_chain_5.png)

