---
layout: post
title: "Test ONNX Model on Jetson Device"
permalink: /_posts/ONNXJetson
---

I tested our HeadCam ONNX model on Nvidia Jetson Orin device. Get benchmark data

```
TensorRT: float16
  Average Latency: 5.26 ms
  Min Latency: 4.60 ms
  Max Latency: 7.06 ms
  Throughput (FPS): 190.21

TensorRT: float32
  Average Latency: 7.77 ms
  Min Latency: 6.82 ms
  Max Latency: 8.70 ms
  Throughput (FPS): 128.70

CUDA: float32
  Average Latency: 17.95 ms
  Min Latency: 17.15 ms
  Max Latency: 23.43 ms
  Throughput (FPS): 55.70

CUDA: float16
  Average Latency: 12.62 ms
  Min Latency: 11.96 ms
  Max Latency: 20.48 ms
  Throughput (FPS): 79.26

CPU:
  Average Latency: 88.00 ms
  Min Latency: 83.04 ms
  Max Latency: 104.02 ms
  Throughput (FPS): 11.36
```
