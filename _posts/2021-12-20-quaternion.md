---
layout: post
title: Linear space of unit quaternions
---

Many game engineers know that unit quaternions correspond to rotations, but fewer are familiar with their linear-space properties. This article has no novelty, but I'll explore that aspect and discuss when it's useful (and why it's not popular in games).

## Interpolation

Interpolation of rotations is the main reason why game devs use quaternions. It's impossible to interpolate rotation matrices directly.

### Interpolate multiple quaternions
SLERP (spherical linear interpolation) is a shortest spherical curve to interpolate quaternions, but this is not well suited for interpolating three or more quaternions, because a curve that chains multiple SLERPs has derivative discontinuity at each connection.

The classic [Shoemake's paper](https://www.engr.colostate.edu/ECE481A2/Readings/Rotation_Animation.pdf), which introduced quaternion to computer graphics in 1985, already shows the solution using Bézier curve. Bézier curve on a sphere (in any dimensions) can be defined by a spherical version of de Casteljau's algorithm, whose lerp in each step is relpaced by SLERP. B-spline interpolation also works, because B-spline curves can be expressed as a piecewise-Bézier curve.

Details about spherical interpolation: [Spherical averages and applications to spherical splines and interpolation by Buss, Fillmore](https://dl.acm.org/doi/10.1145/502122.502124)

Another approach is to interpolate quaternions in 4-d linear space using spline curves (such as Bézier, B-spline, Hermite spline, or whatever you waant), and project the curve onto 3-sphere of unit quaternions. You only need to avoid passing the vicinity of zero to avoid division by zero (or a value near zero).

### Interpolate in linear space, not in quaternion space

Let $ \mathbb{H} $ be the set of unit quaternions, which is a unit 3-sphere in 4-d linear space. Consider a 3-d linear space $ \mathbb{R}^3 $, which is tangent to $ \mathbb{H} $ at the identity quaternion $ I $ (north pole).

Define a map $exp: \mathbb{R}^3 \rightarrow \mathbb{H} $ by

$$ exp(\omega)=(cos \theta,\frac{sin \theta}{\theta} ​\omega) $$

, where $ \omega=(\omega_x​, \omega_y​, \omega_z​) $ and $ \theta = \left\lVert \omega \right\rVert $. 

Via this exponential map and its inverse map, you can move between linear space and sphere back and forth, except the south pole $-I$ of the sphere. (In math terminology, exp is an [exponential map](https://en.wikipedia.org/wiki/Exponential_map_(Lie_theory)) from Lie algebra to Lie group, but I skip the math details.)

If we limit the exponential map to a ball around the origin, the mapping becomes one-to-one. In particular, the ball of radius $ \pi /2 $ maps exactly to the northern hemisphere of 3-sphere. An interesting property is that distances from the identity are preserved: the geodesic distance from the north pole I to $ \exp(X) $ on the sphere is exactly $ \| X \| $.

The inverse map,

$$ \log : S^3 \setminus \{ -I \} \rightarrow \mathbb{R}^3 $$

is defined everywhere except at the south pole. The south pole, or actually the whole southern hemisphere is ignorable in practice: A rotation can be represented by either q or -q, so whenever a quaternion falls into the southern hemisphere, we can simply flip its sign and move it to the northern hemisphere.

Notable mapping other than exp and log, are [Cayley transform](https://en.wikipedia.org/wiki/Cayley_transform) and [stereographic projection](https://en.wikipedia.org/wiki/Stereographic_projection).

These mappings allow us to interpolate in a linear space rather than on the quaternion sphere. The idea is simple: map the quaternions into the linear space, interpolate the resulting vectors, and map the result back to 3-sphere. The log function contains an inverse cosine, which is a bit expensive, while the interpolation path is better than Cayley transform.

This approach is quite common in robotics, but much less common in game graphics. I think that the main reason is that linear interpolation in linear space doesn't correspond to SLERP (except one end of the interpolation is the origin/north pole). Also, SLERP animation looks smoother (specifically, angular velocity is kept constant) especially when the rotating angle is large.

Still, interpolation in linear space has some appealing advantages. It naturally avoids quaternion sign ambiguities, works well when blending many rotations, and often fits the constraints of robotic systems, where we want to avoid large rotations near the singularity. It is also possible to interpolate translations SE(3) and rotations SO(3) together in a single 6-dimensional vector space.

## Combination of rotations

Quaternions are efficient to combine rotations. Composing two rotations only requires a quaternion multiplication, which is cheaper than multiplying two rotation matrices. On the other hand, if you only need to rotate a single vector, using a quaternion is usually slower than using a rotation matrix. 

Unfortunately, in linear space, there's no simple formula to combine rotations.

## Compression in linear space

A vector in linear space needs only 3 numbers (x, y, z), whereas a quaternion has 4 numbers (w, x, y, z), and a rotation matrix has 9 numbers. Memory usage is 96 bits, if numbers are 32-bit float format.

For disk storage, it is possible to compress a rotation into less than 96 bits.

Here's a way to compress by using linear space. This also keeps the precision well: Map a quaternion to a 3-ball by log, and decompose it into a normalized 3d vector $\omega$ (which is actually a rotation axis) and a norm $\theta$ (rotation angle). $\omega$ becomes 2 numbers by using octahedron unit-vector encoding (see reference below). And you can further compress each float (e.g. uniform quantization).

Reference:
- [Quaternion quantization: part 1](https://marc-b-reynolds.github.io/quaternions/2017/05/02/QuatQuantPart1.html) This articles compares many different compression schemes.
- [Practical Parameterization of Rotations Using the Exponential Map](https://www.cs.cmu.edu/afs/cs/user/spiff/www/moedit99/expmap.pdf)
- [On Floating-Point Normal Vectors](https://coburggraphicslab.github.io/files/Meyer10OFN.pdf) octahedron normal vectors. This is [the implementation in Unity shader](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.core/Runtime/Lighting/SurfaceCache/Common.hlsl) OctahedralSphereToSquare

## Linear space of unit dual quaternions

Linear space of unit dual quaternion is 6-dimensional. exp and log map are simple because their Taylor expansion (in matrix space) can be simplified using the dual number $ \epsilon ^ 2 = 0 $. See details here: [Dual Quaternions for Rigid Transformation Blending by Kavan et al.](https://users.cs.utah.edu/~ladislav/kavan06dual/kavan06dual.pdf)
