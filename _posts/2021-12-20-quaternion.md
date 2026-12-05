---
layout: post
title: Linear space of quaternions
---

I came across a few documents on quaternion for junior game devs, without practical point of view. They were like old math textbooks. So I decided to write about such things, which may be less familiar to many game devs. Updated in 2026-11-30.

## Combination of rotations

Quaternion is useful when you combine rotations, because multiplication of quaternions requires less arithmetics than that of rotation matrices. On the other hand, rotating only one vector is slower.

## Interpolation
### Interpolate multiple quaternions
This is the main reason why we use quaternion in games, and it is hard to achieve with rotation matrices.

SLERP (spherical linear interpolation) is a well-known method to interpolate quaternions, but this is not great to interpolate three or more quaternions, as there're non-smooth changes of SLERPs. A classic [Shoemake's paper](https://www.engr.colostate.edu/ECE481A2/Readings/Rotation_Animation.pdf), which introduced quaternion to computer graphics in 1985, already shows the solution by using Bézier interpolation. Bézier curve on a sphere (in any dimensions) can be defined by SLERP multiple times with de Casteljau's algorithm. B-spline interpolation works too, because it's always a piecewise-Bézier curve. 

It is also possible to interpolate quaternions in 4-d linear space (by Bézier, B-spline, Hermite spline, or whatever), and project them to 3-sphere of unit quaternions, but you need to avoid passing the vicinity of zero.

### Interpolate in linear space, not in quaternion space

Let $ H $ be the set of unit quaternions. It is known that there's an injective function called exponential map $exp: \mathbb{R}^3   \rightarrow H $,

$$ exp(\omega)=(cos \theta,\frac{sin \theta}{\theta} ​\omega) $$

, where

$$ \omega=(\omega_x​, \omega_y​, \omega_z​), \theta=∥\omega∥. $$

This linear space $ \mathbb{R}^3 $ is actually the tangent space of the sphere of unit quaternions at the identity element $ I $ (a.k.a. north pole). In mathematitians' words, this is called a <i>Lie algebra</i> (corresponding to the <i>Lie group</i> of quaternions $SU(2)$), but the game devs should not be scared. It is just a 3-dimensional space where we live in the real life. You can use the knowledge of interpolation in 3-d space. Via the exponential map, you can travel to the quaternions' sphere, except for the south pole $ -I $. Its inverse map is $log: H\backslash \{-I\} \rightarrow \mathbb{R}^3$, while it's undefined at the south pole $-I$.

Details about spherical interpolation: [Spherical averages and applications to spherical splines and interpolation by Buss, Fillmore](https://dl.acm.org/doi/10.1145/502122.502124)

We can avoid the complex calculation of spherical interpolations, by doing it in linear space: You can transform quaternions to vectors in $\mathbb{R}^3$ via $log$, interpolate them, and finally send them back to quaternion space via $exp$. $log$ at $-I$ is undefined, but it doesn't matter because you can use $I$ insteadm since both $I$ and $-I$ correspond to the same identity rotation.

Interpolation in Lie algebra (=linear space) is popular in roboticsm but not in games, probably because SLERP doesn't correspond to the linear interpolation in $\mathbb{R}^3$. SLERP is preferred for smooth rotation animation. Also, log is a little expensive since it has an inverse trigonometric. But Linear algebra method is useful when you have many quaternions to interpolate. You can avoid south pole without thinking (robots often have such restriction of rotating motion). It is also possible to interpolate translations and rotations altogether in 6-dimensional space.

## Compact Size

Many people know that quaternion is more compact than rotation matrix, because a quaternion only needs 4 numbers (w, x, y, z), whereas a 3×3 matrix has 9 numbers. But this is misleading because:

- A quaternion is usually compressed into 3 floats or even smaller size, especially for disk storage. Reference: [Quaternion quantization: part 1](https://marc-b-reynolds.github.io/quaternions/2017/05/02/QuatQuantPart1.html)
- In some situations, you might want to convert a quaternion to a matrix. For instance, if you rotate many vectors with the same quaternion, then using a rotation matrix is faster.

### Compress quaternions in linear space

There's a way to pack a quaternion in $\mathbb{R}^3$, and it is quite efficient in terms of precision. The algorithm is: Get an axis part (unit 3d-vector) $\omega$ and an angular part $\theta$ from a quaternion, and then pack $\omega$ by <i>octahedron unit-vector encoding</i>. Reference:

- [Practical Parameterization of Rotations Using the Exponential Map](https://www.cs.cmu.edu/afs/cs/user/spiff/www/moedit99/expmap.pdf)
- [On Floating-Point Normal Vectors](https://coburggraphicslab.github.io/files/Meyer10OFN.pdf) octahedron normal vectors. There's [implementation in Unity shader](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.core/Runtime/Lighting/SurfaceCache/Common.hlsl) OctahedralSphereToSquare

## Linear space of unit dual quaternion

Linear space of unit dual quaternion is a 6-dimensional linear space. And its exp and log map are simple because their Taylor expansion can be simplified using the dual number $ \epsilon ^ 2 = 0 $. See details here: [Dual Quaternions for Rigid Transformation Blending by Kavan et al.](https://users.cs.utah.edu/~ladislav/kavan06dual/kavan06dual.pdf)