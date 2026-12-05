---
layout: post
title: "How to set up AWS sagemaker-tensorflow-gpu docker in windows desktop"
permalink: /_posts/Sagemaker
---

Install on Dell XPS 15 9570

1. Download ubuntu-18.04.1-desktop-amd64.iso from Ubuntu webside

2. Download balenaetcher from https://www.balena.io/etcher and install it

3. Prepare a USB key and format to fat32 format

4. In windows Disk Management shrink your disk to maintain enough space for Ubuntu install e.g. 200GB

5. Launch Etcher and flash ubuntu-18.04.1-desktop-amd64.iso  into your USB key

6. Boot laptop and press F2 -> BIOS Setup,  System Configuration -> SATA Operation, Change SATA Operation from "RAID On" to "AHCI", Apply. and disable "Secure Boot Control" Apply and Exit. This will reboot the laptop, and provide several boot options

7. Select "Install third-party software for graphic and Wi-Fi hardware, Flash, MP3 and other media", Check "Turn off Secure Boot" and enter a password that you'll need later

8. In "Installation Type", select "something else", then setup your main logic ext4 partition and linux-swap partition

9. Install linux. Create user and passwd, After done, unplug USB key and start reboot, you can enter dual boot options

10. Reboot into Ubuntu, select "Software & Updates" → Additional Drivers → NVIDIA driver

11. If you want to reboot into windows, you need to reset SATA Operation, Change SATA Operation from "AHCI" to  "RAID On" in BIOS

12. Install docker for linux https://docs.docker.com/install/linux/docker-ce/ubuntu/

13. Install nvidia-docker 
    ```bash
    # If you have nvidia-docker 1.0 installed: we need to remove it and all existing GPU containers
    sudo docker volume ls -q -f driver=nvidia-docker | xargs -r -I{} -n1 docker ps -q -a -f volume={} | xargs -r docker rm -f
    sudo apt-get purge -y nvidia-docker
    # Add the package repositories
    curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \
      sudo apt-key add -
    distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
    curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
      sudo tee /etc/apt/sources.list.d/nvidia-docker.list
    sudo apt-get update
    # Install nvidia-docker2 and reload the Docker daemon configuration
    sudo apt-get install -y nvidia-docker2
    sudo pkill -SIGHUP dockerd
    # Test nvidia-smi with the latest official CUDA image
    sudo docker run --runtime=nvidia --rm nvidia/cuda:9.0-base nvidia-smi
    ```

14. Create a folder and put these files into it [Dockerfile.gpu]({{ '/assets/files/Dockerfile.gpu' | relative_url }}) [sagemaker_tensorflow_container-1.0.0.tar.gz]({{ '/assets/files/sagemaker_tensorflow_container-1.0.0.tar.gz' | relative_url }}) , and run

    ```bash
    sudo docker build -f Dockerfile.gpu -t imagemetrics/sagemaker-tensorflow-container-gpu:1.0.1 .
    ```

15. Run docker 
    ```bash
    sudo docker run --runtime=nvidia -it --name im-sagemaker-gpu -v /home/devuser/DeepLearning:/work imagemetrics/sagemaker-tensorflow-container-gpu:1.0.1 /bin/bash
    ```