## New Name: PrusaSlicer
As of Slic3r PE (Prusa Edition) 2.0 the slicer was renamed to **PrusaSlicer** 2.0. Slic3r PE pre 2.0 is still supported via `--slicer=slic3r-pe`, post 2.0 additionally `--slicer=prusa` (print3r 0.2.5 or later) is available.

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

