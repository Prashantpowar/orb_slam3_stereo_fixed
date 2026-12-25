# ORB-SLAM3 Stereo Fixed

This repository is a modified version of [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3), incorporating the stereo-fixed implementation from [ORB-SLAM3-STEREO-FIXED](https://github.com/zang09/ORB-SLAM3-STEREO-FIXED).

The modifications primarily focus on improving compatibility with newer development environments.

## Modifications

- Successfully tested on **Ubuntu 24.04**.
- Tested with **ROS 2 Jazzy**.
- Tested with **OpenCV 4.6.0**.
- Updated the project build configuration from **C++11 to C++14**.

## Requirements

Install the required dependencies listed in the original [ORB-SLAM3 repository](https://github.com/UZ-SLAMLab/ORB_SLAM3).

## Build Instructions

**1. Clone the repository**

```bash
git clone https://github.com/Prashantpowar/orb_slam3_stereo_fixed.git ORB3_SLAM
```

**2. Navigate to the repository**

```bash
cd ORB3_SLAM
```

**3. Build the project**

```bash
chmod +x build.sh
./build.sh
```

## Build Output

After a successful build:

- `libORB_SLAM3.so` will be generated in the `lib/` directory.
- Executable binaries will be generated in the corresponding `Examples/` directories.

## Acknowledgements

This repository is based on the following projects:

- [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3)
- [ORB-SLAM3-STEREO-FIXED](https://github.com/zang09/ORB-SLAM3-STEREO-FIXED)

Thanks to the original authors and contributors for their work.

## License

Refer to the original repository's license and ensure the applicable license and copyright notices are preserved in this modified repository.