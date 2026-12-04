---
layout: post
title: "Orientation Advection"
permalink: /_posts/OrientationAdvection
---

### Motivation
- User edits orientation data in current frame
- This tool will advect this modification to forward and backward frames

### Algorithm
- User provides orientation data and confidence data in current frame
- Apply motion vector to transform orientation and confidence data to forward and backward frames. 
- Combine new data with initial data
- Apply other effects: blurring boundary, fade out etc.

### Example
Real-life: 20 frames, user’s input in frame 10, with blurred boundary and fade out
![Example]({{ '/assets/images/OrientationAdvection.png' | relative_url }})

<video controls playsinline preload="metadata" style="width: 100%; max-width: 640px;">
  <source src="{{ '/assets/videos/tree_arrow.mp4' | relative_url }}" type="video/mp4">
</video>
