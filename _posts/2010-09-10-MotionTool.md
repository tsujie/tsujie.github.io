---
layout: post
title: "Auryn Motion Tool"
permalink: /_posts/MotionTool
---

### Task Description
- Provide an interactive tool to help artists verify motion vectors and create motion confidence from motion vector disparity and footage disparity

### System Introduction
The system interface is as follows:

![Motion Tool]({{ '/assets/images/motion_tool_interface.png' | relative_url }})

There are two windows: control panel (parameter settings) and data viewer (display images). Using this tool, the artist can navigate footage, forward motion vector, backward motion vector, motion vector warping image, and motion confidence. The artist can also control the parameters to generate desired confidence or edit the confidence value directly. The final result (motion vector and confidence) is saved as an EXR file (motion vector in RGB channels and confidence in Alpha channel) that can be applied in rendering.
