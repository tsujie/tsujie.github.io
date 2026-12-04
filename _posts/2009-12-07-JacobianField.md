---
layout: post
title: "Jacobian Field Generation"
permalink: /_posts/JacobianField
---

### Motivation
- Provide a tool to help artists create orientation field easily in 2D situation.
- Artists would like provide simple strokes to modify orientations in some locations, then the tool should generate the whole orientation field automatically.

### Algorithm
- User input initial orientation map and weight map
- Apply Gradient Vector Flow (GVF) to compute orientation field
- Results affected by weight map and control parameters 
- Speedup by GPU with CUDA (200 sec /frame -> 0.5 sec / frame)
![Single Frame Jacobian]({{ '/assets/images/Jacobian1.png' | relative_url }})

### Coherent Jacobian
- Extend GVF to image sequences
- Temporal coherence as a constraint
- Handle distortion by smoothing scale factor automatically
- Handle non-coherence by smoothing Jacobian field 

<video controls playsinline preload="metadata" style="width: 100%; max-width: 640px;">
  <source src="{{ '/assets/videos/dancinggirl_src_render.mp4' | relative_url }}" type="video/mp4">
</video>

<video controls playsinline preload="metadata" style="width: 100%; max-width: 640px;">
  <source src="{{ '/assets/videos/dancinggirl_coh_render.mp4' | relative_url }}" type="video/mp4">
</video>