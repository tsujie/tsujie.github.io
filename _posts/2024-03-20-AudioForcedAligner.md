---
layout: post
title: "Audio Forced Aligner Benchmark"
permalink: /_posts/AudioAligner
---

### Test using Montreal-Forced-Aligner [GitHub - MontrealCorpusTools/Montreal-Forced-Aligner: Command line utility for forced alignment using Kaldi](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner)

- The original mfa running time is


```
Running on AWS c7g.2xlarge (arm64):
	Create transcript time : 35.21 s
	Forced alignement time : 232.44 s
	Compute viseme activation time : 0.01 s
Running on AWS g5.2xlarge (amd64, nvidia a10g GPU):
	Create transcript time : 19.65 s
	Forced alignement time : 269.61 s
	Compute viseme activation time : 0.01 s
```

- If w/o validate and set OMP_NUM_THREADS=8


```
Running on AWS c7g.2xlarge (arm64):
	Create transcript time : 25.07 s
	Forced alignement time : 93.03 s
	Compute viseme activation time : 0.01 s
Running on AWS g5.2xlarge (amd64, nvidia a10g GPU):
	Create transcript time : 19.77 s
	Forced alignement time : 119.68 s
	Compute viseme activation time : 0.01 s
```

- Then we find, we can just use `mfa align_one` to align one file. w/o validation, using `mfa align_one`


```
Running on AWS c7g.xlarge (arm64):
	Create transcript time (faster-whisper int8) : 28.45 s 
	Forced alignement time : 17.89 s 
	Compute viseme activation time : 0.01 s
Running on AWS c7g.2xlarge (arm64):
	Create transcript time : 23.59 s 
	Forced alignement time : 17.83 s 
	Compute viseme activation time : 0.01 s
Running on AWS g5.2xlarge (amd64, nvidia a10g GPU):
	Create transcript time : 19.10 s
	Forced alignement time : 21.45 s
	Compute viseme activation time : 0.01 s
```

- with validation (--ignore_acoustics), using `mfa align_one`


```
Running on AWS c7g.xlarge (arm64):
	Create transcript time (faster-whisper int8) : 28.74 s 
	Forced alignement time : 80.23 s 
	Compute viseme activation time : 0.01 s
Running on AWS c7g.2xlarge (arm64):
	Create transcript time : 23.71 s 
	Forced alignement time : 80.75 s 
	Compute viseme activation time : 0.01 s
Running on AWS g5.2xlarge (amd64, nvidia a10g GPU):
	Create transcript time : 19.27 s
	Forced alignement time : 84.31 s
	Compute viseme activation time : 0.01 s
```

### Test using pyfoal [GitHub - maxrmorrison/pyfoal: Python forced alignment](https://github.com/maxrmorrison/pyfoal)

- Running on AWS c7g.2xlarge (arm64):


```
aligner: p2fa
	running time: 0.82 s
aligner: radtts
	running time: 3.63 s
aligner: mfa
	running time: 94.33 s
```

### Test using fast-whisper to create transcript from audio [GitHub - SYSTRAN/faster-whisper: Faster Whisper transcription with CTranslate2](https://github.com/SYSTRAN/faster-whisper)

- Benchmark data for c7g.xlarge


```
Running on AWS c7g.xlarge (arm64):
	whisper model: large-v3
		compute_type: int8
		running time: 28.45 s
		compute_type: float
		running time: out of memory
	whisper model: large-v2
		compute_type: int8
		running time: 26.75 s
		compute_type: float
		running time: out of memory
	whisper model: large-v1
		compute_type: int8
		running time: 28.41s
		compute_type: float
		running time: out of memory
	whisper model: medium
		compute_type: int8
		running time: 14.51 s
		compute_type: float
		running time: out of memory
	whisper model: small
		compute_type: int8
		running time: 5.86 s
		compute_type: float
		running time: 15.14 s
```

Benchmark data for c7g.2xlarge


```
Running on AWS c7g.2xlarge (arm64):
	whisper model: large-v3
		compute_type: int8
		running time: 11.85 s
		compute_type: float
		running time: 17.81 s
	whisper model: large-v2
		compute_type: int8
		running time: 11.92 s
		compute_type: float
		running time: 18.27 s
	whisper model: large-v1
		compute_type: int8
		running time: 12.40 s
		compute_type: float
		running time: 18.48 s
	whisper model: medium
		compute_type: int8
		running time: 6.28 s
		compute_type: float
		running time: 9.28 s
	whisper model: small
		compute_type: int8
		running time: 2.62 s
		compute_type: float
		running time: 3.32 s
```