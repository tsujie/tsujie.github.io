---
layout: post
title: "Randomness"
permalink: /_posts/Randomness
---

### Task Description
- Explore algorithms of generating noise textures.
- Apply noise texture to footage, Jacobian data.
- Propose algorithms to create coherent noise textures.

### Algorithm
- Instead of using traditional Perlin noise, we use multi-scale wavelet noise which is better than Perlin noise. Because wavelet noise will produce less artifacts.
- Given an input exemplar image (could be A/A'), we first convert it to frequency domain by using FFT. Then analyze its frequency property and figure out band weights. These band weights are used in wavelet noise creation so that the new generated noise texture is similar to input exemplar image. But notice this approach only works for isotropic noise texture. After getting noise texture, we re-map it to exemplar's probability-distribution (same mean and variance).
- Then we can apply a noise texture to perturb footage image or Jacobian field. The user can set different layer blending mode to combine noise texture and footage image. And the user can also set transparent parameters. A typical setting for footage image blending is using "Grain Merge" mode, set transparency to 20. For Jacobian field, the noise is used to perturb orientation. Noise value 0 means no perturbation, 1 means perturb 360 degree. There is no blend mode for Jacobian case, typical transparency is 50.
- In order to apply noise texture to image sequence, we need to keep temporal coherence. We explore several approaches:
  - Wavelet noise can be easily extended to create 3D solid textures. Apply 3D texture to image sequence directly without thinking out motion vector will result in shower-door artifact. Although this artifact is not obvious in our experiments.
  - We do a little extension to wavelet noise so that it can create toroidal textures. A toroidal texture can be used in the dynamic canvas plug-in in Maya. It works well for 3D models but faces distortion problem.
  - We apply bidirectional texture advection technique to create texture sequence. It works for 2D cases but the occlusion will be a problem. In our experiments, this artifacts is not obvious.
  - Use Auryn Coherent Image Analogy render to synthesize an extra noise texture layer first, then blend it with other resources. It makes use of our system to keep coherence, but the texture is blurred and is not flexible for modification

### Results

![Randomness]({{ '/assets/images/Randomness.png' | relative_url }})


