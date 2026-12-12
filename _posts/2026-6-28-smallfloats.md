---
layout: post
title: Small floats
---

When I came to game industry in 2013, I was surprised that many different float formats were used, and realized how I hadn't known about how float behaves. And then I wrote this post, but now it's time to update, because understanding small float formats is getting more important in GPU computing nowadays, including usage in AI training and inference.

# Comparison of floating-point formats

Let's quickly review the half/single/double-precision floating-point format (**FP64, FP32, FP16**).

$$(−1) ^ {sign} * 2 ^ {exponent-bias} * (1+fraction)$$

32-bit float (FP32)'s format is as follows. 

$$ (-1)^{b_{31}} \times 2^{(b_{30}b_{29}\ldots b_{23})_2 - 127} \times (1.b_{22}b_{21}\ldots b_0)_2 $$

FP32 has 8 bits for exponent, and 23 bits for fraction, and the bias value is 127. $()_2$ indicates binary presentation.

Zero exponent (all-zero bits) is used for special values: $\pm 0$ and subnormals (denormalized values). Maximal exponent=$(1...1)_2$ (all-one bits) is used for invalid values: NaN and Inf. Aside from those special cases, FP32's significand (integer part) ranges from $2^{-126}$ to $2^{127}$.

And you can easily see that:

- **Exponent** bit depth accounts for the **range**. If there are more exponent bits, the max value is larger, and the min positive value is smaller.
- **Fraction (Mantissa)** bit depth accounts for the **precision**. If there are more fraction bits, you can express smaller numbers. (It hardly affects the range because the fractional part is always from 1 to the value slightly smaller than 2).

These are crucial viewpoints when you choose a floating-point format in your applications.

**E5M9, FP11 and FP10** have the same expression without sign bits. These are not defined in IEEE-754, but supported in most modern GPUs for the render target formats like **R11G11B10**, **R10G10B10A2** and **R9G9B9E5**. (Reference: [DirectX float rules](https://learn.microsoft.com/en-us/windows/win32/direct3d10/d3d10-graphics-programming-guide-resources-float-rules))

Here's the comparison of float formats. 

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
FP16 can represent integers up to $2048=2^{11}$ (In general, $2^{fractionBitDepth+1}$. You can easily deduce it from the binary expression.). But the next smallest value after 2048 is 2050 (In other words, [ULP](https://en.wikipedia.org/wiki/Unit_in_the_last_place) is 2). FP10 can represent 0, 1, ..., 64, but the next integer is 66.

# Fixed-point format

UNORM (unsigned normalized integer) and SNORM (signed normalized integer) are fixed-point values. UNORM has the uniform values between 0 and 1. For instance, 2-bit UNORM represents 0.0f, 1/3, 2/3, and 1.0f (though UNORM/SNORM are usually 32-bit in graphcis). SNORM represents values between -1 and 1, and the step size of n-bit SNORM is the same as that of (n-1)-bit UNORM.

Only very old GPUs (15+years) support fixed data type, but modern GPU still has fixed point values for texture coordinates, as well as depth formats and render target formats.

## Conversion between fixed and floating point

UNORM/SNORM doesn't take values like 0.5f and 0.25f unlike floats. Floats' fraction part is uniform (fixed-point), but even if the integer part is 1, the step size ([ULP](https://en.wikipedia.org/wiki/Unit_in_the_last_place)) isn't the same as that of UNORM/SNORM. So the conversion between UNORM and float has errors for any number except 0 and 1.

## GPU support of texture filtering

Fixed-point value is implicitly used for UV coordinates for texture filtering. UV offset is also fixed-point value. Despite that [DirectX Spec]( https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm#7.18.16.1%20Texture%20Addressing%20and%20LOD%20Precision) says that there's at least 8-bit subpixel precision, but it seems that float textures could be filtered with even lower precision on some GPUs. This could be an issue when you need a precise value but you sample a FP32 lookup table with bi/tri-linear sample mode.

Some mobile GPUs apparently don't support bilinear filtering of FP16 textures.

# Small floats in graphics

## Small floats in render targets

Many games use render targets with small float format, but it's not only to reduce memory usage, but also for saving read/write cost. On mobiles, memory read/write consumes a lot more electricity than ALUs, therefore can be the main cause thermal throttling.

R11G11B10 is widely used in games as a color target, and R16G16B16A16 is used only where the precision matters. 

The typical issue with R11G11B10 is that transparent objects are getting less blue (more yellow-ish) as they are rendered with alpha blending, because rasterization does truncation rounding (which makes the value smaller, while the shader arithmetic uses round-to-near), and the blue channel accumulates more rounding errors than other channels during overdraw. By adjusting tone mapping, the error may be less visible in the final color output.

R9G9B9E5 has less precision issue than R11G11B10 (Reference [D3D12 Revised Support For R9G9B9E5 Format](https://microsoft.github.io/DirectX-Specs/d3d/D3D12R9G9B9E5Format.html)), but as of 2025, many GPUs don't have the full support yet (such as alpha blending).

When a float is rendered into smaller float, it is automatically rounded with truncation (like ftoi). If the render target uses fixed-point float (like SNORM), SRGB, or integer, the rounding method is round-to-nearest-even. See [DirectX specification](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm#3.2%20Data%20Conversion) for details.

During the rasterization from FP32 to FP16 (FP32 in the shader, FP16 for render target), the out-of-range values are automatically clamped. But if the render target has smaller formats like FP11 and FP10, you need to clamp the values in the shader, otherwise such value may turn into NaN. [Output-Merger Stage](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-output-merger-stage)

## FP16 for ALUs

There's a good presentation on this topic: [FP16 Shaders in Frostbite](https://gdcvault.com/play/1034306/FP16-Shaders-in)

By replacing FP32 by FP16, you can potentially reduce the VGPR count in the shader. Many GPU debugging tools can show the VGPR count in the shader binary. If the VGPR count decreases, more threads(wavefronts) potentially run concurrently, which improves overall GPU performance as long as the shader is ALU-bound (If the shader perf is texture-bound, the perf may become worse due to cache thrashing). On mobiles, many shaders benefit from FP16, since the register size is quite limited.

You should avoid using FP16 to high-frequency information when it requires high precision. Specular lighting is one of such examples, and the lighting results change sharply in a small region of the screen (of course, it depends on materials). As you can see the Unity URP shader [BRDF.hlsl](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.universal/ShaderLibrary/BRDF.hlsl) (Find DirectBRDFSpecular function), **half** is used almost everywhere but the specular calculation uses float.

You also need to be careful about FP16 overflow during calculation. In the same function (DirectBRDFSpecular in [BRDF.hlsl](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.universal/ShaderLibrary/BRDF.hlsl)), you can see that specular BRDF is clamped to 1K, despite that the total lighting results is clamped to 65.5K at the end of the pixel shader to avoid NaN. But I can imagine the reasons: If the specular BRDF is so sharp that specular term by one of lights overflows, INF continues to exist during adding lighting result by each light, therefore the entire lighting result gets white-out. But if you clamp specular at BRDF level, other lights still contribute to the final result as well as emissive and indirect lighting.

### FP16 in Unity shader
The presentation that I mentioned above is about FP16 in Frostbite shader, so I'll write about Unity here.

In Unity shader, **half** is a hint of FP16 (~~**real**~~ is a deprecated FP16 hint). Unity shader compiler translates half data type to FP32, FP16, or relaxed float (the device determines the usage of FP16 or FP32 at loading time), depending on target platforms. If the platform doesn't support FP16, half is just float. Meta Quest seems to convert half to FP16 faithfully, while Android heavily uses relaxed float, and iOS often ignores half. On certain platforms, the shader compilers seem to refuse the implicit FP16/FP32 conversion, so the programmers need to use FP16 consistently in the shader.

## Vertex attributes compression

FP16 is also useful for compressing vertex attributes. (Some mobile GPUs support only FP16 for shader interpolators.)

However, with compute-based rasterization or mesh shader pipeline, you are no longer restricted to traditional vertex buffer layouts. Instead, you can define custom vertex formats, enabling more aggressive compression. This can be particularly beneficial when rendering massive numbers of meshes or triangles, where vertex and index buffers can consume a significant amount of GPU memory.

- [A Deep Dive into Nanite Virtualized Geometry](https://advances.realtimerendering.com/s2021/Karis_Nanite_SIGGRAPH_Advances_2021_final.pdf) See the slide of "Compression" and later slides.
- [Rendering Point Clouds with Compute Shaders and Vertex Order Optimization](https://arxiv.org/abs/2104.07526) This paper uses custom fixed-point format for vertex position based on LOD level for point cloud rendering.
- [Meshlet Compression](https://gpuopen.com/learn/mesh_shaders/mesh_shaders-meshlet_compression/)

In raytracing, DXR offers a way to compress the vertex position in CLAS (acceleration structure for clustered geometry). Reference: [Cluster input geometry encoding](https://github.com/microsoft/DirectX-Specs/blob/master/d3d/Raytracing2.md#compressed1-position-encoding)

## Future

Latest GPU supports BF16 and [FP8](https://developer.nvidia.com/blog/floating-point-8-an-introduction-to-efficient-lower-precision-ai-training/) for AI usage, and [Nvidia DLSS4](https://research.nvidia.com/labs/adlr/DLSS4/) uses FP8 for training. They could be exposed to shaders for neural rendering in the future?
