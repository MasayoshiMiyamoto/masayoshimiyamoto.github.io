---
layout: post
title: Spotlight shadow aliasing (especially of hair)
---

The first half of this article is about spotlight shadow aliasing. The last section is about how I tackled with the hair shadow aliasing issue.

# Aliasing
The harsh reality for graphics engineers and artists is that most people don't care about lighting. Physical correctness doesn't matter. They don't care even if the shadow is disabled. But aliasing is a real problem, because anyone can notice it. Especially, shadow aliasing is a very common problem. Although, finding a root cause is often quite complicated since you need to have a good understanding about rendering passes in your runtime. And mitigating the issue could be a tradeoff with performance.

There're many good textbooks on this topic:
- Book [Real-time rendering](https://www.realtimerendering.com/), 4th edition, Section 5.4, Aliasing And Antialiasing
- [Physically Based Rendering, 7.1 Sampling Theory](https://www.pbr-book.org/3ed-2018/Sampling_and_Reconstruction/Sampling_Theory)

In this article, I will focus on practical problems with spotlight shadow and thin geometry in real-time rendering.

# Aliasing of spotlight shadow
Spotlight shadow is usually implemented using shadowmapping within the light frustum. Shadow texels near the far plane of the light frustum are sparse, and are often low-resolution from the view space. This causes low-frequency artifacts due to undersampling of the shadowmap. Using a wide angle for spotlight cone aggravates the undersampling. (Unfortunately, artists often prefer such lights because it's convenient to light up wide area without placing many lights.)

For example, imagine a human character standing in a room under a ceiling spotlight, and his shadow is on the wall. As the camera gets closer to the shadow, it looks more blocky (spatial aliasing), because many screen pixels fall on to the same shadow texel. 

By using PCF (percentage-closer filtering), the shadow will be softer and the edges will look less jaggy, but the blockiness will be spread over more screen pixels. Also, PCF's the shadow evaluation is not very accurate, especially if the shadow caster has high-frequency geometry (e.g. hair, foliage), which causes shadow flickering (temporal aliasing) when the shadow caster is animated.

# Depth precision
Depth values' precision depends on the depth texture format, but when it comes to spotlights, it also depends on the projection matrix's precision. [Depth inversion (reverse Z)](https://www.cs.cornell.edu/~paulu/tightening.pdf) is useful to improve numerical accuracy, but it's also important to adjust the frustum to lower the spotlight's near-far ratio $f/n$ ($f, n$ are far and near plane's distance from the light source). Note that artists often set very small values to $n$.

Low-precision shadow depth causes artifacts like light leaks (e.g. shadow acne, peter panning), and such artifacts are often temporally unstable as the camera or shadow-caster move.

As I wrote in the beginning, incorrectness is less critical than aliasing, but if incorrect shadow has temporal aliasing, it looks much worse. Flickering exists in the real world, such as twinkling stars, but we must render it realistically.

## Cascaded Shadowmap
Cascaded shadowmaps is a common technique for directional light, but it's also useful for spotlights. Depth will become more precise as each cascade has smaller f/n. Each cascade can have different resolutions, so that shadow texel size become close to the screen pixels' size. On the flip side, there'll be transition artifacts between cascades, and sampling such shadow will become more expensive.

## Hero shadow (per-object shadowmap)
Hero shadow, or inset shadow in Unreal engine, is a high-quality shadowmap surrounding an important character. The shadow depth has good precision since the frustum tightly covers the bound of the character. Besides higher resolution, it's also possible to apply different filtering techniques, such as PCF with a larger kernel. However, the discrepancy in shadow quality could be conspicuous between the character's shadow and other shadows.

Note that there can be a maximum of MN hero shadows for M spotlights and N characters. You may need to limit the number of hero shadows, or automatically resize the hero shadowmaps, if there are too many hero shadows at the same time.

Update in 2023: 
- [Shadow Techniques from Final Fantasy XVI](https://www.jp.square-enix.com/tech/library/pdf/2023_FFXVIShadowTechPaper.pdf)) implementes "closeup shadow map" along with tiled-deferred shadow. 
- [Virtual Shadow Maps in Fortnite Chapter 4](https://www.unrealengine.com/tech-blog/virtual-shadow-maps-in-fortnite-battle-royale-chapter-4) replaces per-object shadow map by virtual shadow maps with unified shadow path.

# High-frequency geometry and filtering size
PCF shadow generally reduces spatial aliasing, but if you increase shadowmap size to get better shadow shapes, you may also want to increase the filter kernel size in order to keep the penumbra size. You also need a large filter kernel if the shadow is high-frequency (depth fluctuates a lot).

On the other hand, PCF shadow of thin geometry (e.g. power lines, fences, etc.) often disappears due to inaccurate shadow evaluation around the edges, or becomes almost invisible by large filter kernel. When the geometry or the light is animated, the shadow could reappear every now and then, and this could be quite noticeable. 

Also, large filter kernel is bad for GPU performance.

If the shadow resolution is low, PCF shadow of high-frequency geometry is totally blocky (e.g. spotlight shadow of hair, vegetation). And the blocky shadow flickers as the geometry is animated.

# Prefiltered shadow
By using prefiltered shadow techniques (ESM, EVSM, VSM, MSM), you can make wider/softer shadows much cheaper, because filtering pass can be separated from lighting pass. It is also possible to generate mips, which reduces aliasing, while traditional shadowmap can't have mips.

[Exponential shadow maps](https://jankautz.com/publications/esm_gi08.pdf) (ESM) is a soft shadow technique, and its shadow test approximates hard shadow's step function by an exponential curve. Depth values are stored in exponential space in a single-channel float texture. It's cheaper than other prefiltered techniques (EVSM, VSM, MSM) in terms of both memory usage and encoding/decoding arithmetics.

While the exponential curve is a smooth function, there is a problem with FP32's precision and upper limit, especially around the steep part of the curve. Less steep curve makes more light bleeding. Hack solution is proposed in [Lighting Research at Bungie](https://advances.realtimerendering.com/s2009/SIGGRAPH%202009%20-%20Lighting%20Research%20at%20Bungie.pdf) by Chen, Tatarchuk. But it may not be a big deal for transparent objects like smoke.

The long-tailed part of the exponential curve has another problem. As the shadow receiver gets far from the shadow caster, the penumbra behaves like hard shadow ("Overdarkening" in the Bungie's presentation). This is physically incorrect, as the shadow should be softer instead. "Overdarkened" shadow does not match with other object's shadow, and is very noticeable. For instance, if the character hair shadow uses ESM, hair shadow on the face is soft, but hair shadow on the floor is think and blobby. I'll discuss this in the next section.

I also experimented VSM (Variance Shadowmap)​, EVSM (Exponential Variance Shadowmap), and MSM (Moment Shadowmap)​, but none of them is perfect. ALl of them have light bleeding and the limitation of FP32. And GPU memory usage is bigger than ESM. MSM can handle more complex depth distribution, but the implementation is too complicated to use in game runtime.

# Application to character hair
Recently (in 2022), I was looking into a character's hair whose shadow was heavily flickering under spotlights. (Sorry, I can't put videos and screenshots!)

The playable characters had strand-based hair, and the flickering was less severe with card hair. The shadow also had a low-frequency spatial aliasing (blocky). So, at least, the hair needed more shadow resolution. I made a high-res hero shadow around hair's bounding sphere. As I increase the PCF kernel size, the hair shadow shape got much better. But it wasn't enough to remove the flickering.

Strand-based hair has a procedural geometry at runtime. Line segments are generated from strands, and the number of line segments is determined based on screen coverage in render target. Therefore the geometry could differ in shadowmap and in the main screen (btw, line-list is rendered in shadow pass, while compute rasterization is used in main screen). For this reason, doing the traditional shadow test sounded nonsense to me. 

Also, lines are extremely jaggy, high-frequency data. According to [DirectX 12 rasterization rules](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules), line width is fixed to 1 pixel. The hair wiggle in sub-texel level.

I chose ESM instead of PCF, to have much bigger kernel. Hero shadowmap's tight frustum is also nice in terms of the precision of exponential depth.

I used 2D gaussian filter as prefiltering. As it's a [separable filter](https://en.wikipedia.org/wiki/Separable_filter), it's equivalent to applying 1D gaussian filter twice, in x and y direction in a compute shader. So the filtering cost is only O(N). As I increase the filter kernel size, the hair shadow stopped flickering. However, ESM's overdarkening issue remained.

### Transparent shadowmap
In reality, hair fiber has a translucent layer called cuticle. But the shadow map lacks information about hair thickness or hair fiber coverage, which makes it impossible to tell the shadow transparency. For this, I made a 2-RT (render target) shadow texture. RT 1 is ESM (exponential depth), and blend op is min Z (as we use [reversed Z](https://developer.nvidia.com/blog/visualizing-depth-precision/)). RT 2 is for transmittance. As transmittance is multilicative (a*b*...), but there's no blend op for multiplication. So I converted it to log space, and used additive blend (Recall that $ log(ab) = log(a)+log(b) $). I can't use one 2-channel texture, since I use separate blend ops. To sum up, what I render hair in its shadow pass:
- RT 1 (R32): exp(depth). Blend op is Min Z (depth is a reversed Z)
- RT 2 (R32): log(transmittance). Blend op is Add.

But what is the transmittance of each hair fiber? Here are my ideas:

- User-defined value in each strand
- Adjust skewness of projection matrix. This is because hair lines are width=1 in texel space regardless of the distance from the light source, but the width in view space depends on it. (e.g. make hair lines more transparent if they are far from the light source.) The same idea is "Phone-wire AA" in [Graphics gems for games: Findings from Avalanche Studios](https://advances.realtimerendering.com/s2012/Avalanche/Persson_GraphicsGemsForGames.pptx​)
- Take into account the angle of hair and light. if the hair fiber is vertical to the light direction, it's most transparent.

The first one might be sufficient, but the artists need to set it up carefully. So I combined the second and the third one, that computes transmittance at runtime.

### Prefiltering
As transmittance is [pre-multiplied alpha](https://developer.nvidia.com/content/alpha-blending-pre-or-not-pre), in theory, it is prefilterable. But log(transmittance) is not. For this reason, I converted transmittance out of log space in prefiltering pass. And the prefiltered transmittance is stored in smaller float format (R16_UNorm).

You can then generate mips to both ESM and transmittance. ESM and transmittance should have the same number of mip levels.

### Composition with character's opaque shadow
The overdarkening issue is gone in this way. The next problem is how to compose hair shadow with character's shadow. Well, composing shadow is just a multiplication of shadow values (= visibility = transmittance), but their penumbra (particularly its size) should look consistent.

If the character head's shadow is low-res, and if the hair shadow has very good quality, the transition is noticeable. It looks like only hair is floating in the air. This is taken as another aliasing issue, which human can easily perceive, since shadow penumbra size is kind of aliasing frequency.

For the character shadow, we probably need a high-res hero shadow. And the PCF should be sufficiently large, otherwise, the shadow is too sharp and outline of head is too visible despite there's lots of hair. (I haven't experimented non-PCF shadow yet)

### Future
These are what I haven't experimented yet.
- Better hair transmittance model,
- More temporal stability,
- GPU scheduling to update multiple hero shadows,
- Variable resolution of hero shadow (based on screen coverage, or spotlight's strength, etc).
