**Print3r** works natively with **Slic3r** and **Slic3r Prusa Edition** aka **Slic3r PE**, both with their command-line interfaces.

## Install

Either go to 
- [Slic3r.org](https://slic3r.org/) or [Slic3r github](https://github.com/slic3r/Slic3r)
- [Slic3r PE github](https://github.com/prusa3d/Slic3r)

or on Debian/Ubuntu:
```
% sudo apt install slic3r slic3r-prusa3d
% sudo ln -s /usr/bin/slic3r-prusa3d /usr/bin/slic3r-prusa
```

## Usage

In order to support all settings via command line, a temporary profile is created on the fly which is passed to `slic3r` or `slic3r-prusa`, so you are not limited to their command-line arguments but its full set of settings.

### Start Gcode

The Start Gcode (`start_gcode`) is executed at first before bed and nozzle is heated up:

```
<START GCODE>
... ; Gcode created by slic3r / slic3r-pe
```