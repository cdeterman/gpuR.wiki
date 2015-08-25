##Known Ubuntu 12.04 Issues

**Unable to find GL headers**

You need to install `mesa-common-dev` to get the GL headers.

```sh
sudo apt-get install mesa-common-dev
```

**Unable to link to OpenCL with NVIDIA card**

You need to create a symbolic link to the nvidia opencl implementation 
```sh
# 32 bit
sudo ln -s /usr/local/cuda-7.0/lib64/libOpenCL.so /usr/lib/i386-linux-gnu/libOpenCL.so
# 64 bit
sudo ln -s /usr/local/cuda-7.0/lib64/libOpenCL.so /usr/lib/x86_64-linux-gnu/libOpenCL.so
```

