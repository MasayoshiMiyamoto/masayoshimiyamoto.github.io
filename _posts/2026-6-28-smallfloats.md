---
layout: post
title: Small floats
---

When I entered game industry in 2013, I was surprised that many different float formats were used, and realized how I hadn't known about how float behaves. Nowadays, understanding low-precision floating-point formats is getting more important in GPU computing. I'll also share some real-world examples.

# Floating-point formats in graphics

Here's the overview of half/single/double-precision floating-point format (**FP64, FP32, FP16**).

Let's start with FP32 (FP64 and FP16 have similar representations). FP32 consists of 1 sign bit, 8 exponent bits, and 23 fraction bits. The exponent bias is 127. And "normalized values" of FP32 represents a number as:

$$ (-1)^s \times 2^{e-127} \times (1.f)_2 $$

where, $ s $ is the sign bit, $ e $ is the stored exponent, $ f $ is the fractional part.
The subscript 2 indicates binary representation.

Two exponent values are reserved for special cases:

- Exponent = 0 (all zero bits): Represents zero and subnormal (denormalized) numbers.
- Exponent = 255 (all one bits): Represents infinity (Inf) and NaN (Not a Number).

For normalized values, the significand ranges from $ 1.0 $ to $ 2-2^{-23} $.

From this, we can make two important observations:

- **Exponent bits determine the range**. More exponent bits means that you can represent both larger values and smaller positive values.
- **Fraction (mantissa) bits determine the precision.**. More fraction bits means that you can represent values with finer precision. In other words, you can distinguish smaller differences between nearby values. The fraction bits have little effect on the overall range (because the significand of a normalized number always lies between 1 and 2).

These are crucial viewpoints when you choose a floating-point format in your applications.

## Other floating-point formats used in graphics

**FP11** and **FP10** use a similar representation but omit the sign bit, allowing them to represent only nonnegative values.

These formats are not defined by IEEE 754 but are supported by Direct3D for formats such as **R11G11B10_FLOAT**.

Another format, *R9G9B9E5*, uses a shared 5-bit exponent and three 9-bit mantissas to represent RGB values. Unlike FP11 and FP10, it does not use a separate exponent for each channel.

Reference: [DirectX float rules](https://learn.microsoft.com/en-us/windows/win32/direct3d10/d3d10-graphics-programming-guide-resources-float-rules)

## Comparison of float formats

| Overall bits | Sign bits | Exponent bits | Fraction bits |
| --- | --- | --- | --- |
| 64 | 1 | 11 | 52 |
| 32 | 1 | 8 | 23 |
| 16 | 1 | 5 | 10 |
| 14 | 0 | 5 | 9 |
| 11 | 0 | 5 | 6 |
| 10 | 0 | 5 | 5 |

Interestingly, but likely intentionally designed, small floats (from FP16 to F10) have the same bit depth of exponent. Therefore, their ranges are almost the same (from 0 to around 65.5K).

## Example of precision
FP16 can represent integers up to $2048=2^{11}$ (In general, $2^{fractionBitDepth+1}$. You can easily deduce it from the binary representation.). But the next representable value after 2048 is 2050 (In other words, [ULP](https://en.wikipedia.org/wiki/Unit_in_the_last_place) is 2). FP10 can represent 0, 1, ..., 64, but the next integer is 66. 

As the magnitude increases, the spacing between consecutive representable values also increases, reducing the absolute precision.

# Fixed-point format
Unlike floating-point formats, fixed-point formats have uniform precision throughout their representable range.

UNORM (unsigned normalized integer) and SNORM (signed normalized integer) are fixed-point values. UNORM has the uniform values between 0 and 1. For instance, 2-bit UNORM represents 0.0f, 1/3, 2/3, and 1.0f (though UNORM/SNORM are mostly 8 or 16 bit in graphcis). SNORM represents values between -1 and 1, and the step size of n-bit SNORM is the same as that of (n-1)-bit UNORM.

Only on very old GPUs (15+years) support fixed-point arithmetic for shaders. Nevertheless, modern graphics are still using fixed-point representations for texture formats, depth buffers, and render targets. Texture coordinate for texture sampling is also fixed-point precision.

## Conversion between fixed and floating point

UNORM/SNORM can't represent values like 0.5, 0.25, etc. unlike float. Despite the fact that float's fractional part is uniform (fixed-point), the step size ([ULP](https://en.wikipedia.org/wiki/Unit_in_the_last_place)) differs from that of UNORM/SNORM.
As a result, converting between UNORM/SNORM and floating-point formats introduces rounding errors, except for 0 and 1 (and -1 for SNORM).

## GPU support of texture filtering

GPUs may (afaik, all GPUs) internally use fixed-point representations for texture addressing (uv coordinates for filtering), and biliear filtering doesn't guarantee FP32 accuracy.
According to [DirectX Spec]( https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm#7.18.16.1%20Texture%20Addressing%20and%20LOD%20Precision), there's at least 8-bit subpixel precision. (though some GPUs seem to filter a float texture with even lower precision.)
This could be an issue when you need a precise value but you sample a FP32 lookup table with bi/tri-linear sample mode. When numerical accuracy is critical, load texels (or use buffers, not textures) directly and interpolate manually in the shader instead of using hardware texture filtering.

Some mobile GPUs don't support bilinear filtering of FP16 textures. Vulkan exposes a feature flag for this. [VkFormatFeatureFlagBits](https://docs.vulkan.org/refpages/latest/refpages/source/VkFormatFeatureFlagBits.html)

# Small floats in render targets (and artifacts)

Small floating-point formats are commonly used for render targets in games, not only to reduce memory usage but also to save read/write cost.

This is important on mobiles, where memory accesses can consume significantly more electricity than ALUs, which can be the main cause thermal throttling.

Many games use R11G11B10_FLOAT for "HDR" color buffers, R16G16B16A16_FLOAT is used where higher precision matters, or alpha channel is required.

## R9G9B9E5
Another interesting format is R9G9B9E5, which uses a shared exponent across RGB channels. In many cases, R9G9B9E5 has better color precision than R11G11B10 , although it's not the case when RGB components have significantly different magnitudes. Microsoft introduced expanded support for R9G9B9E5 render targets, UAVs, and alpha blending a few years ago ([D3D12 Revised Support For R9G9B9E5 Format](https://microsoft.github.io/DirectX-Specs/d3d/D3D12R9G9B9E5Format.html)). But it's dependent on hardware and driver support. As of 2025, many GPUs haven't have the full support yet.

## Rounding at output-merger stage
When a float in the shader output is written into smaller float format, it is automatically rounded with truncation (round-toward-zero, which is like ftoi), according to [DirectX specification](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm#3.2%20Data%20Conversion). 

For integer and normalized formats (UNORM, SNORM and sRGB), different rounding rules apply. Integer conversions uses round-to-nearest-even, while normalized formats have their own specified rounding behavior.

FP16, FP11, and FP10 have smaller maximum values than FP32. When writing FP32 shader outputs to FP16, the out-of-range values (except Inf, NaN) are automatically clamped.
But if the render target has FP11 or FP10, you need to clamp the values in the shader, otherwise such value may turn into NaN. Reference: [Output-Merger Stage](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-output-merger-stage)

## Example of artifact
When I was working on FFXV, an artist complained to me that volumetric effects get yellow-ish when overdrawn. It's because the render target was with R11G11B10 using alpha blending, and the color actually gets less blue during overdraws.
Due to truncation rounding (which makes the value smaller, while the shader arithmetic uses round-to-near) at output-merger stage, and the blue channel accumulates more rounding errors (quantization errors) than other channels. 
By adjusting tone mapping, the error may be less visible in the final color output.

# FP16 for ALUs
There's a good presentation on this topic: [FP16 Shaders in Frostbite](https://gdcvault.com/play/1034306/FP16-Shaders-in)

By replacing FP32 by FP16, you can potentially reduce the VGPR (Vector General-Purpose Registers) count used by the shader. Many GPU profilers/debuggers can report the VGPR count in the compiled shader binary.

Reducing register pressure may allow more wavefronts to execute concurrently, increasing GPU occupancy and potentially improving overall performance. This is particularly beneficial for ALU-bound shaders, although the actual performance gain depends on the GPU architecture and the shader's bottlenecks.

If the VGPR count decreases, more threads (wavefronts) potentially run concurrently, which improves overall GPU performance as long as the shader is ALU-bound. Higher occupancy is not always better, for example, if the shader perf is texture-bound, the perf may become worse due to cache thrashing. On mobiles, many shaders benefit from FP16, since the register size is often constrained.

## Choice of FP16/FP32 and examples
You should avoid using FP16 to calculation involving high-frequency information that requires high precision. Specular lighting is one of such examples, and the lighting results change sharply in a small region of the screen (of course, it depends on materials). As you can see the Unity URP shader [BRDF.hlsl](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.universal/ShaderLibrary/BRDF.hlsl), in DirectBRDFSpecular function, **half** is used almost everywhere but the specular calculation uses float.

You also need to be careful about FP16 overflow during calculations. For example, $ a \* (b+c) $ is mathematically the same as $ a \* b + a \* c$, and the first one is computationally more precise in general, but some input could cause overflow to only the first one.

In the same function (DirectBRDFSpecular in [BRDF.hlsl](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.universal/ShaderLibrary/BRDF.hlsl)), you can see that specular BRDF is clamped to 1K, despite that the total lighting results is clamped to 65.5K at the end of the pixel shader to avoid NaN. Why clamp the specular term so aggressively? I can guess the reasons: If the specular BRDF is so sharp that specular term by one of lights overflows, INF continues to exist during adding lighting result by each light, therefore the entire lighting result gets white-out. But if you clamp specular at BRDF level, other lights still contribute to the final result as well as emissive and indirect lighting.

To conclude, when using FP16, preventing overflow during calculations is as important as clamping the final output.

### FP16 in Unity shaders
The presentation that I mentioned above is about FP16 in Frostbite shader, so I'll write about Unity here.

In Unity shader, **half** is the hint to use FP16  at runtime (~~**real**~~ is a deprecated FP16 hint). Unity shader compiler translates half data type into FP32, FP16, or relaxed float (the device determines the usage of FP16 or FP32 at loading time), depending on target platforms. On platforms that don't support FP16, half is simply treated as float. Reference: [Use 16-bit precision in shaders]( https://docs.unity.com/en-us/engine/7000.0/manual/materials-and-shaders/shaders/writing-custom/shader-writing/sl/writing-shader-writing-shader-programs-hlsl/sl-use16bit-precision-in)

Android/Vulkan relies on relaxed float (RelaxedPrecision), while Meta Quest/Vulkan seems to honor half to use FP16 consistently. iOS/Metal often ignores half. On certain platforms, the shader compilers reject the implicit conversion between FP16 and FP32, so programmers need to use FP16 consistently throughout their shaders.

## Vertex attributes compression

FP16 is also useful for compressing vertex attributes. (Some mobile GPUs support only FP16 for shader interpolators.)

However, with compute-based rasterization or mesh shader pipelines, you are no longer restricted to traditional vertex buffer layouts. You have much more freedom in how vertex data is stored and decoded, allowing for more aggressive compression schemes. This can be particularly beneficial when rendering massive numbers of meshes or triangles, where vertex and index buffers can consume a significant amount of GPU memory.

- [A Deep Dive into Nanite Virtualized Geometry](https://advances.realtimerendering.com/s2021/Karis_Nanite_SIGGRAPH_Advances_2021_final.pdf) See the slide of "Compression" and later slides.
- [Rendering Point Clouds with Compute Shaders and Vertex Order Optimization](https://arxiv.org/abs/2104.07526) This paper uses custom fixed-point format for vertex position based on LOD level for point cloud rendering.
- [Meshlet Compression](https://gpuopen.com/learn/mesh_shaders/mesh_shaders-meshlet_compression/)

In raytracing, DXR offers a way to compress the vertex position in CLAS (acceleration structure for clustered geometry). Reference: [Cluster input geometry encoding](https://github.com/microsoft/DirectX-Specs/blob/master/d3d/Raytracing2.md#compressed1-position-encoding)

## Future?

Latest GPU supports BF16 and [FP8](https://developer.nvidia.com/blog/floating-point-8-an-introduction-to-efficient-lower-precision-ai-training/) for AI usage, and [Nvidia DLSS4](https://research.nvidia.com/labs/adlr/DLSS4/) uses FP8 for training. They could be exposed to shaders for neural rendering in the future?
