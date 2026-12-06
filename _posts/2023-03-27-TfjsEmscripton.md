---
layout: post
title: "TFJS Emscripton Performance Benchmark on Device"
permalink: /_posts/AnnotationTool
---

We pass `-g` compile option when builing.
Then inspect in Chrome, click performance tab, record and check the profile data

For Safari iPhone, we can connect iPhone webpage to Mac through safari developer tools. Then in timelines tab, record the profiling and export.
The safari seems not showing the original function name, we can use `wasm-objdump` to dump the wasm to a file

For our Onboarding Emscripton app which uses TFJS, we found the bottle neck on mobile device is `readPixels` which grabs the output data from gpu to memory.
We test to use float16 texture
```
  tf.env().set('WEBGL_FORCE_F16_TEXTURES', true);
  tf.env().set('WEBGL_RENDER_FLOAT32_ENABLED', false);
  tf.env().set('WEBGL_VERSION', 1);
```
It looks like we can get 10-20% speedup on mobile devices