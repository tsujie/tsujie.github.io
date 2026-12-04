---
layout: post
title: "Comparison of Text-To-Motion Techs"
permalink: /_posts/TextToMotion
---

We integrate the following text to motion techniques in our demo running on an AWS graviton c7g.xlarge instance (arm64).


|Model|	Conference|	Diffusion Model|	Output Data|	Inf1 Running Time (196frames)|	Graviton Running Time (196frames)|	Example|
|--|--|--|--|--|--|--|
|MDM Neuron|	ICLR2023|	✔️|	3D joints|	3 secs|	N/A |	![]({{ '/assets/images/MDM_neuron.gif' \| relative_url }})|
|MDM PyTorch|	ICLR2023|	✔️|	3D joints|	45 secs|	31 secs	| ![]({{ '/assets/images/MDM_pytorch.gif' \| relative_url }})|
|MotionDiffuse|	arXiv 2022|	✔️|	3D joints|	85 secs|	96 secs|![]({{ '/assets/images/MotionDiffuse.gif' \| relative_url }})|	
|ReMoDiffuse|	ICCV2023|	✔️|	3D joints|	15.34 secs|	15.19 secs, 20.29 secs(float32)|![]({{ '/assets/images/ReMoDiffuse.gif' \| relative_url }})|	
|MotionLatentDiffusion|	CVPR2023|	✔️	|3D joints|	27.97 secs|	21.55 secs|![]({{ '/assets/images/MotionLatentDiffusion.gif' \| relative_url }})|	
|UDE|	CVPR2023|	✔️|	SMPL poses|	48 secs|	37 secs||		
|Text-to-Motion|	CVPR2022|	✖️|	3D joints|	0.69 secs|	0.56 secs	|![]({{ '/assets/images/TextToMotion.gif' \| relative_url }})|	
|TM2T	|ECCV2022|	✖️|	3D joints|	0.65 secs	| 0.81 secs	|![]({{ '/assets/images/TM2T.gif' \| relative_url }})|	
|FLAME|	AAAI2023|	✔️|	SMPL poses|	307.68 secs|	199.94 secs||		
|MotionGPT|	NeurIPS2023|	✖️|	3D joints|	2.46 secs|	5.35 secs|![]({{ '/assets/images/MotionGPT.gif' \| relative_url }})|		
|T2M-GPT|	CVPR2023|	✖️|	3D joints|	8.45 secs|	9.29 secs	|![]({{ '/assets/images/T2MGPT.gif' \| relative_url }})|	
|PriorMDM|	arXiv 2023|	✔️|	3D joints|	50 secs|	37 secs|![]({{ '/assets/images/priorMDM.gif' \| relative_url }})|		
|InterGen|	arXiv 2023|	✖️|	two person 3D joints|	44 secs|	29 secs|![]({{ '/assets/images/InterGen.gif' \| relative_url }})|		
|TEACH|	3DV2022|	✖️|	SMPL poses|	0.21 secs|	0.29 secs||		
|MotionCLIP|	ECCV2022|	✖️|	3D joints|	0.20 secs|	0.12 secs	|![]({{ '/assets/images/MotionCLIP.gif' \| relative_url }})|	
|MoMask|	CVPR2024|	✖️|	3D joints||		6.93 secs|![]({{ '/assets/images/MoMask.gif' \| relative_url }})|		
|FlowMDM|	CVPR2024|	✔️|	3D joints	||	132.17 secs|![]({{ '/assets/images/FlowMDM.gif' \| relative_url }})|		
