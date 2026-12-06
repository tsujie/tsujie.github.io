---
layout: post
title: "Avatar3D Pipeline"
permalink: /_posts/Avatar3DPipeline
---

This is a sparetime project I cooperated with Umesh Shukla. First we trained a depth estimation model (Avatar3DNet) from a synthesized human face dataset. We generate this dataset using metahuman.
Some examples of the training data:

![Example1]({{ '/assets/images/Avatar3DNet_data1.png' | relative_url }})

![Example2]({{ '/assets/images/Avatar3DNet_data2.png' | relative_url }})

![Example3]({{ '/assets/images/Avatar3DNet_data3.png' | relative_url }})

Then we combine these face image with random background image + augmentations to generate the final training dataset. 
This is an example of our Avatar3DNet model output:

<video controls playsinline preload="metadata" style="width: 100%; max-width: 640px;">
  <source src="{{ '/assets/videos/Avatar3D_output.mp4' | relative_url }}" type="video/mp4">
</video>

After capturing the 3D face mesh, we attach it to a 3D figurine model and print it with a 3D printer.

Our Avatar3DNet model works well for portrait, smooth face pictures due to our training dataset. For general face picture, we apply this pipeline

```mermaid
graph TD;
 InputImage-->FaceAlignAndCrop-- wearing glasses -->RemoveGlasses--> CheckFacePose -- Is not front view --> FacePoseCorrection;
 FaceAlignAndCrop-- not wearing glasses --> CheckFacePose;
 FacePoseCorrection --> SuperResolution-FaceEnhance;
 SuperResolution-FaceEnhance --> Avatar3DNet;
 CheckFacePose-- Is front view --> CheckIfNeedFaceEnhance-- Face Enhance? --> SuperResolution-FaceEnhance;
 CheckIfNeedFaceEnhance-- Not need face enhance --> Avatar3DNet;
 Avatar3DNet -- good enough --> Output;
 Avatar3DNet -- not good enough --> MakeupTransfer;
 MakeupTransfer --> Avatar3DNet;
 Output --> GenerateVideo --> GenerateHighResolutionMesh;
```

Raw input:

![]({{ '/assets/images/avatar3d_monalisa.png' | relative_url }}) 

![]({{ '/assets/images/avatar3d_mona_result.png' | relative_url }}) 

Apply makeup transfer:

![]({{ '/assets/images/avatar3d_mona_transfer.png' | relative_url }}) 
	
![]({{ '/assets/images/avatar3d_mona_makeup_result.png' | relative_url }}) 

Apply face pose fix:

![]({{ '/assets/images/avatar3d_mona_transfer_rotate.png' | relative_url }}) 

![]({{ '/assets/images/avatar3d_mona_makeup_rotate_result.png' | relative_url }}) 

Apply super resolution: use GFPGAN

![]({{ '/assets/images/avatar3d_mona_transfer_rotate_super.png' | relative_url }}) 

![]({{ '/assets/images/avatar3d_mona_makeup_rotate_super_result.png' | relative_url }}) 


