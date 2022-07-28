# Clone and filter a source

![manual_clonefilter_0](https://brunoherbelin.github.io/vimix/images/manual_clonefilter_0.png)
![manual_clonefilter_1](https://brunoherbelin.github.io/vimix/images/manual_clonefilter_1.png)
![manual_clonefilter_2](https://brunoherbelin.github.io/vimix/images/manual_clonefilter_2.png)

# Available filters

## Delay

Add a delay between time of input (original source) and output (rendering of clone). 
Delay can be up to 2 seconds.

![manual_filter_delay](https://brunoherbelin.github.io/vimix/images/manual_filter_delay.png)

## Resample

Change the resolution of the input (original source) to a larger or smaller output (rendering of clone).

Example of quarter-resolution resampling (divide resolution by four):
![manual_filter_downsample](https://brunoherbelin.github.io/vimix/images/manual_filter_downsample.png)

## Blur

**`Gaussian` Two-pass [Gaussian](https://en.wikipedia.org/wiki/Gaussian_blur) filter **
> Radius: change the size of the Gaussian kernel (1.0 means 100% of image height)
> /!\ Large radius highly impact GPU usage

![manual_filter_blur_gaussian](https://brunoherbelin.github.io/vimix/images/manual_filter_blur_gaussian.png)

**`Scattered` Single-pass hashed blur (random dispatch of pixels inside an area)**  
> Radius: change the size of the hashing area (1.0 means 100% of image height)
>
> Iterations: from 0.0 (1 iteration) to 1.0 (30 iterations) for extra shuffling of scattered pixels

![manual_filter_blur_scattered](https://brunoherbelin.github.io/vimix/images/manual_filter_blur_scattered.png)

**`Opening` Scattered blur with morphological operator [Opening](https://en.wikipedia.org/wiki/Opening_(morphology))** 
> Radius: change the size of the circular structuring element (1.0 means 100% of image height)

![manual_filter_blur_opening](https://brunoherbelin.github.io/vimix/images/manual_filter_blur_opening.png)

**`Closing` Scattered blur with morphological operator [Closing](https://en.wikipedia.org/wiki/Closing_(morphology))**
> Radius: change the size of the circular structuring element (1.0 means 100% of image height)

![manual_filter_blur_closing](https://brunoherbelin.github.io/vimix/images/manual_filter_blur_closing.png)

**`Fast` Speed-optimized 5 x 5 non-configurable Gaussian blur**

![manual_filter_blur_fast](https://brunoherbelin.github.io/vimix/images/manual_filter_blur_fast.png)

## Sharpen

Unsharp mask
![manual_filter_sharpen_unsharpmask](https://brunoherbelin.github.io/vimix/images/manual_filter_sharpen_unsharpmask.png)

Convolution
![manual_filter_sharpen_convolution](https://brunoherbelin.github.io/vimix/images/manual_filter_sharpen_convolution.png)

Edge
![manual_filter_sharpen_edge](https://brunoherbelin.github.io/vimix/images/manual_filter_sharpen_edge.png)

Black hat
![manual_filter_sharpen_blackhat](https://brunoherbelin.github.io/vimix/images/manual_filter_sharpen_blackhat.png)

White hat
![manual_filter_sharpen_whitehat](https://brunoherbelin.github.io/vimix/images/manual_filter_sharpen_whitehat.png)

## Smooth and noise

Bilateral
![manual_filter_smooth_bilateral](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_bilateral.png)

Kuwahara
![manual_filter_smooth_kuwahara](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_kuwahara.png)

Opening
![manual_filter_smooth_opening](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_opening.png)

Closing
![manual_filter_smooth_closing](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_closing.png)

Erosion
![manual_filter_smooth_erosion](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_erosion.png)

Dilation
![manual_filter_smooth_dilation](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_dilation.png)

Remove noise
![manual_filter_smooth_removenoise](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_removenoise.png)

Add noise
![manual_filter_smooth_add_noise](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_add_noise.png)

Add grain
![manual_filter_smooth_add_grain](https://brunoherbelin.github.io/vimix/images/manual_filter_smooth_add_grain.png)

## Edge

Sobel
![manual_filter_edge_sobel](https://brunoherbelin.github.io/vimix/images/manual_filter_edge_sobel.png)

Freichen
![manual_filter_edge_freichen](https://brunoherbelin.github.io/vimix/images/manual_filter_edge_freichen.png)

Threshold
![manual_filter_edge_thresholding](https://brunoherbelin.github.io/vimix/images/manual_filter_edge_thresholding.png)

Contour
![manual_filter_edge_contour](https://brunoherbelin.github.io/vimix/images/manual_filter_edge_contour.png)

## Alpha

Chromakey
![manual_filter_alpha_chromakey](https://brunoherbelin.github.io/vimix/images/manual_filter_alpha_chromakey.png)

Lumakey
![manual_filter_alpha_lumakey](https://brunoherbelin.github.io/vimix/images/manual_filter_alpha_lumakey.png)

Fill transparency
![manual_filter_alpha_fill](https://brunoherbelin.github.io/vimix/images/manual_filter_alpha_fill.png)

# Custom filter with [ShaderToy](https://www.shadertoy.com/) coding

Select 'Custom shader' in the Clone panel, and Open the editor:
![manual_shadertoy_0](https://brunoherbelin.github.io/vimix/images/manual_shadertoy_0.png)

Enter your code and clic 'Build' to recompile the shader:
![manual_shadertoy_1](https://brunoherbelin.github.io/vimix/images/manual_shadertoy_1.png)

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


**Example to create a source with code generating graphics:**


1. Create a source with appropriate resolution and clone it;
![manual_shadertoy_2](https://brunoherbelin.github.io/vimix/images/manual_shadertoy_2.png)

2. Open the Shader code editor
![manual_shadertoy_3](https://brunoherbelin.github.io/vimix/images/manual_shadertoy_3.png)

3. Go to [a ShaderToy filter page](https://www.shadertoy.com/view/fdGBz3) and copy the code:
![manual_shadertoy_5](https://brunoherbelin.github.io/vimix/images/manual_shadertoy_5.png)

4. Back in the shader editor of vimix, paste the code and hit 'Build' :
![manual_shadertoy_4](https://brunoherbelin.github.io/vimix/images/manual_shadertoy_4.png)


# Chain multiple filters

Cloning a clone source allows applying a second level of filter on top of the first filtered clone. 
No limitation in the number of clones or the combination of filters.

![manual_filter_chain_0](https://brunoherbelin.github.io/vimix/images/manual_filter_chain_0.png)
![manual_filter_chain_1](https://brunoherbelin.github.io/vimix/images/manual_filter_chain_1.png)
![manual_filter_chain_2](https://brunoherbelin.github.io/vimix/images/manual_filter_chain_2.png)
![manual_filter_chain_3](https://brunoherbelin.github.io/vimix/images/manual_filter_chain_3.png)
![manual_filter_chain_4](https://brunoherbelin.github.io/vimix/images/manual_filter_chain_4.png)
![manual_filter_chain_5](https://brunoherbelin.github.io/vimix/images/manual_filter_chain_5.png)

