As of Slic3r PE 2.0 the slicer was renamed to **PrusaSlicer** 2.0 and available `--slicer=prusa` (since `print3r` 0.2.5+).

## Installation
Either try latest unstable version:
```
git clone https://github.com/prusa3d/PrusaSlicer
cd PrusaSlicer
mkdir build
cd build
cmake .. -DSLIC3R_WX_STABLE=1
make install
```
or [download PrusaSlicer-2.0.0.tar.gz](https://github.com/prusa3d/PrusaSlicer/archive/version_2.0.0.tar.gz) and
```
tar xfvz version-2.0.0.tar.gz
cd PrusaSlicer-version_2.0.0
mkdir build
cd build
cmake .. -DSLIC3R_WX_STABLE=1
make
sudo make install
```
after that `/usr/local/bin/prusa-slicer` and `/usr/local/share/PrusaSlicer/` is installed.

