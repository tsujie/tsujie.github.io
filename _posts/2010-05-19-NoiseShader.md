---
layout: post
title: "Auryn Noise Shader"
permalink: /_posts/NoiseShader
---

### Task Description
- Figure out how to compute correct band weights for dynamic canvas application
- How to set up a good way to process non-toroidal (or not perfect toroidal) texture
Show experiments.

### Algorithm
- We compute band weights based on user's input and zoom factor
- Apply these band weights, new noise texture is synthesized on-the-fly

### Variance Compensation
When we use kernel widen policy, more samples will be evaluated. The variance will smaller than unwiden case. So we first compensate this difference. And we also would like the variance to be 1 for any scale factor <= -1. So another compensation is imported. As shown in this figure

![Noise Shader Compensation]({{ '/assets/images/variance_compensate.png' | relative_url }})

### UI

![Noise Shader UI]({{ '/assets/images/NoiseShaderUI.png' | relative_url }})

