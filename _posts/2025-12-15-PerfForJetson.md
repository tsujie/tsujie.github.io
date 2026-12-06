---
layout: post
title: "How to Build perf for Jetson"
permalink: /_posts/PerfForJetson
---

We want to use `perf` to investigate the performance of our app on Nvidia Jetson device.  It seems we cannot install `perf` from apt directly. We need to build perf from source code.

- Download jetson linux source  for the correct version

```
wget https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v4.0/sources/public_sources.tbz2
 
tar -xjf public_sources.tbz2
cd Linux_for_Tegra/source/
tar -xjf kernel_src.tbz2
cd kernel/kernel-jammy-src/tools/perf/
apt install flex bison libelf-dev libdw-dev libaudit-dev libslang2-dev libnuma-dev libperl-dev python3-dev
make
# install
cp perf /usr/bin/perf

# It needs privilege mode on docker container, so we test it on Jetson device outside of docker

git clone https://github.com/brendangregg/FlameGraph

# run your app needs to be investigated

# use ps to find your app's process id e.g. 1322746
cd FlameGraph/
sudo perf record -F 99 -p 1322746 -g -o perf.data -- sleep 10
sudo perf script > out.perf
./stackcollapse-perf.pl out.perf > out.folded
./flamegraph.pl out.folded > profile.svg

```
