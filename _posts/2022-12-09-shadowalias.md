---
layout: post
title: Spotlight shadow aliasing (and hair shadow)
---

The first half of this article is about spotlight shadow aliasing. The last section is about how I tackled with the hair shadow aliasing issue.

# Aliasing
The harsh reality for graphics engineers and artists is that most people don't care about the physical correctness of lighting. They don't care even if the shadow is off. But aliasing is a real problem, because anyone can notice it. Especially, shadow aliasing is a very common problem. Although, finding a root cause is often quite complicated since you need to have a good understanding about rendering passes in your runtime. And mitigating the issue could be a tradeoff with performance.

The following articles illustrate the theory of this topic:
- [Physically Based Rendering, 7.1 Sampling Theory](https://www.pbr-book.org/3ed-2018/Sampling_and_Reconstruction/Sampling_Theory)
- Book [Real-time rendering](https://www.realtimerendering.com/), 4th edition, Section 5.4, Aliasing And Antialiasing

In this article, I focus on practical problems in real-time rendering.

# Aliasing of spotlight shadow
Spotlight shadow is usually implemented using shadowmaps rendered within the light frustum. Shadow texels near the far plane of the light frustum are sparse, and are often low-resolution from the view space. This causes low-frequency artifacts due to undersampling of the shadowmap. Using a wide cone angle for spotlight aggravates the undersampling. (Unfortunately, artists often prefer such lights because it's convenient to light up wide area without placing many lights.)

For example, imagine a human character standing in a room under a ceiling spotlight, and his shadow is on the wall. As the camera gets closer to the shadow, it looks more blocky (spatial aliasing), because many screen pixels map on to the same shadow texel.

By using PCF (percentage-closer filtering), the shadow will be softer and the edges will look less jaggy, but the blockiness will be spread over more screen pixels. Also, PCF shadow evaluation can cause unconvincing results, especially if the shadow caster has high-frequency geometry (e.g. hair, foliage), which causes shadow flickering (temporal aliasing) when the shadow caster is animated.

# Depth precision
Depth values' precision depends on the depth texture format, but when it comes to spotlights, it also depends on the projection matrix's precision. [Depth inversion (reverse Z)](https://www.cs.cornell.edu/~paulu/tightening.pdf) is useful to improve numerical accuracy, but it's also important to adjust the frustum to lower the spotlight's near-to-far ratio $f/n$ ($f, n$ are far and near plane's distance from the light source). Note that artists often choose unnecessarily small values to $n$.

Low-precision shadow depth causes artifacts like light leaks (e.g. shadow acne, peter panning), and such artifacts are often temporally unstable as camera or shadow-caster moves.

As I wrote in the beginning, physical inaccuracy is less critical than aliasing, but if incorrect shadow has temporal instability, it looks much worse. Flickering does occur in the real world, such as twinkling stars, but we must render it in a physically plausible manner.

## Cascaded Shadowmap
Cascaded shadowmapping is a common technique for directional lights, but it's also useful for spotlights. Depth precision improves as each cascade has smaller $f/n$ value. Each cascade can have different resolutions, so that shadow texel size become close to the screen pixels' size. On the flip side, transition artifacts can appear between cascades, and evaluating the shadow will become more expensive.

## Hero shadow (per-object shadowmap)
Hero shadow, or inset shadow in Unreal Engine terminology, is a high-quality shadowmap that surrounds an important character. The shadow depth has good precision since the frustum tightly covers the character's bounding volume. Besides higher resolution, it's also possible to apply different filtering techniques, such as PCF with a larger kernel. However, the discrepancy in shadow quality could be conspicuous between the character's shadow and other shadows.

Note that there can be up to $MN$ hero shadows for $M$ spotlights and $N$ characters. You may need to limit the number of hero shadows, or dynamically resize each hero shadow, if there are too many hero shadows at the same time.

Update in 2023: 
- [Shadow Techniques from Final Fantasy XVI](https://www.jp.square-enix.com/tech/library/pdf/2023_FFXVIShadowTechPaper.pdf)) implementes "closeup shadow map" along with tiled-deferred shadow. 
- [Virtual Shadow Maps in Fortnite Chapter 4](https://www.unrealengine.com/tech-blog/virtual-shadow-maps-in-fortnite-battle-royale-chapter-4) replaces per-object shadow map by virtual shadow maps with unified shadow path.

# High-frequency shadow-caster and filtering size
PCF shadow generally reduces spatial aliasing, but if you increase shadowmap size to get better shadow shapes, you may also want to increase the filter kernel size in order to maintain the similar penumbra size. You also need a large filter kernel if the shadow is high-frequency (depth fluctuates a lot).

On the other hand, PCF shadow of thin geometry (e.g. power lines, fences, etc.) often disappears due to inaccurate shadow evaluation around the edges, or becomes almost invisible by large filter kernel. When the geometry or the light is animated, the shadow could occasionally reappear, and this could be quite noticeable. 

Also, large filter kernel is bad for GPU performance.

If the shadowmap resolution is low, PCF shadow of high-frequency geometry is totally blocky (e.g. spotlight shadow of hair, vegetation). And the blocky shadow flickers as the geometry is animated.

# Prefiltered shadow
By using prefiltered shadow techniques (ESM, EVSM, VSM, MSM), you can make wider/softer shadows much cheaper, because filtering pass can be separated from lighting pass. It is also possible to generate mips, which reduces aliasing, whereas traditional shadow maps cannot directly benefit from mipmapping.

[Exponential shadow maps](https://jankautz.com/publications/esm_gi08.pdf) (ESM) is a soft shadow technique, and its shadow test approximates hard shadow's step function by an exponential curve. Depth values are stored in exponential space in a single-channel float texture. It's cheaper than other prefiltered techniques (EVSM, VSM, MSM) in terms of both memory usage and encoding/decoding arithmetics.

While the exponential curve is a smooth function, there is a problem with FP32's precision and upper limit, especially around the steep part of the curve. Less steep curve makes more light bleeding. Workaround is proposed in [Lighting Research at Bungie](https://advances.realtimerendering.com/s2009/SIGGRAPH%202009%20-%20Lighting%20Research%20at%20Bungie.pdf) by Chen, Tatarchuk. But it may not be a big deal for transparent objects like smoke.

The long-tailed part of the exponential curve has another problem. As the shadow receiver gets far from the shadow caster, the penumbra behaves like hard shadow ("Overdarkening" in the Bungie's presentation). This is physically incorrect, as the shadow should be softer instead. "Overdarkened" shadow does not match with other object's shadow, and is very noticeable. For instance, if the character hair shadow uses ESM, hair shadow on the face is soft, but hair shadow on the floor is thick and blobby. Bungie used cascaded shadowmap for ESM, but it's not really applicable to hero shadow as its frustum is already tight. I'll discuss this in the next section.

I also experimented VSM (Variance Shadowmap)​, EVSM (Exponential Variance Shadowmap), and MSM (Moment Shadowmap)​, but none of them is perfect. ALl of them have light bleeding and the limitation of FP32. And GPU memory usage is bigger than ESM. MSM can handle more complex depth distributions, but the implementation is too complicated to use in game runtime.

# Case of character hair
Recently (in 2022), I was looking into a character's hair whose shadow heavily flickered under spotlights. (Sorry, I can't put videos and screenshots!)

The playable characters had strand-based hair, and the flickering was more severe than card-based hair. The shadow also had a low-frequency spatial aliasing (blocky). So, at least, the hair needed more shadowmap resolution. I made a high-res hero shadow around hair's bounding sphere. As I increase the PCF kernel size, the hair shadow shape got much better. But it wasn't enough to remove the flickering.

Strand-based hair has a procedural geometry at runtime. Line segments are generated from strands, and the number of line segments is determined based on screen coverage in render target. Therefore the geometry could differ in shadowmap and in the main screen pass (btw, line-list is rendered in shadow pass, while compute rasterization is used in main screen). For this reason, doing the traditional shadow test didn't make much sense. 

As hair lines are represented as one-pixel-wide line primitives ([DirectX 12 rasterization rules](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules) says that line width is fixed to 1 pixel without user controls), they're extremely jaggy. They can also wiggle at a sub-texel scale. For these reasons, they are particularly susceptible to temporal instability and shadow flickering.

I chose ESM instead of PCF, because it allows much larger filter kernels. Hero shadowmap's tight frustum is also nice in terms of the precision of exponential depth.

I used 2D gaussian filter as prefiltering in compute pass. As it's a [separable filter](https://en.wikipedia.org/wiki/Separable_filter), it's equivalent to applying a 1D gaussian filter twice, once in the x direction and once in the y direction. So the filtering cost is only O(N). As I increase the filter kernel size, the hair shadow stopped flickering. However, ESM's overdarkening issue remained.

### Transparent shadowmap
In reality, a hair fiber has a translucent layer called cuticle. Hair fiber is normally thinner than one texel. So a large part of hair shadow should be translucent.

The shadow map lacks information about hair thickness or hair fiber coverage, which makes it impossible to determine the shadow transparency. So I made a 2-RT (render target) shadow texture. RT 1 is ESM (exponential depth), and blend op is Min (as we use [reversed Z](https://developer.nvidia.com/blog/visualizing-depth-precision/)). RT 2 is for transmittance.

Since transmittance accumulates multiplicatively along the light path ($ a \* b \* ...  $), but no hardware supports multiplication blend operation, I converted it in log space and used additive blending, by using the fact that $ \log(ab) = \log(a) + \log(b) $.

To sum up, these are what hair shadow pass renders:
- RT 1 (R32): $ \exp( c \* depth ) $. Blend op is Min. (depth uses reversed Z. c < 88.0f is user-defined)
- RT 2 (R32): $ -\log(transmittance) $. Blend op is Add.

But what is the transmittance of each hair fiber? Here are my ideas:

- User-defined value in each strand
- Adjust skewness of projection matrix. This is because hair lines are width=1 in texel space regardless of the distance from the light source, but the width in view space depends on it. (e.g. make hair lines more transparent if they are far from the light source.) The same idea is "Phone-wire AA" in [Graphics gems for games: Findings from Avalanche Studios](https://advances.realtimerendering.com/s2012/Avalanche/Persson_GraphicsGemsForGames.pptx​)
- Take into account the angle of hair and light. if the hair fiber is vertical to the light direction, it's most transparent.

The first one might be sufficient, but the artists need to set it up carefully. So I combined the second and the third one, that computes transmittance at runtime.

### Prefiltering
As transmittance is [pre-multiplied alpha](https://developer.nvidia.com/content/alpha-blending-pre-or-not-pre), in theory, it is prefilterable. But -log(transmittance) is not. So I converted it to linear space before prefiltering. And I prefiltered both ESM and transmittance with the same 2d gaussian filter kernel. The prefiltered transmittance is stored in a R16_UNorm texture.

After prefiltering, we can generate mipmaps. You should prefilter both ESM and transmittance to the same mip levels, while the number of mip levels is up to your choice.

### Composition with character's opaque shadow
In this way, the over-darkening issue is fixed. The next challenge is how to compose the hair shadow with the character's shadow. Mathematically, composing shadow is just a multiplication of shadow values (= visibility = transmittance), but their penumbra (particularly its size) should look consistent.

If the character head's shadow is low-res, and if the hair shadow has very good quality, the transition is noticeable. It looks like only hair is floating in the air. This is taken as another aliasing issue, which human can easily perceive, since shadow penumbra size is kind of aliasing frequency.

For the character shadow, we probably need a high-res hero shadow. And the PCF should be sufficiently large, otherwise, the shadow is too sharp and outline of head is too visible despite there's lots of hair. (I have not yet experimented non-PCF shadow.)

### Discussions
These are what I haven't experimented yet.
- Improve hair transmittance model that has smoother transition to character shadow,
- More temporal stability,
- GPU scheduling to update multiple hero shadows,
- Variable size of hero shadow (based on screen coverage, or spotlight's strength, etc).
