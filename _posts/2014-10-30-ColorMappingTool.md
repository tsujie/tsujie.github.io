---
layout: post
title: "Color Mapping Tool"
permalink: /_posts/ColorMappingTool
---

### Motivation
- Apply color property in exemplar (A image) to subject image (B image)
- Minimize user's interaction and provide reasonable result

### System Introduction
The system interface is as follows:

![Color Mapping Tool]({{ '/assets/images/ColorMappingTool.png' | relative_url }})

There are five windows: control panel (parameter settings), input image window (display input image), reference image window (display reference image), output window (display color mapping result image), statistical info window (display statistical info such as histogram). We also provide interactive tool to help user define specific color space mapping correspondences. User can draw some strokes in input image and reference image. The system will create clusters based on these strokes and compute the transformation from input clusters to reference clusters. Then every pixel in the input image will be mapped to a new pixel based on its weighted distances to all of clusters.
