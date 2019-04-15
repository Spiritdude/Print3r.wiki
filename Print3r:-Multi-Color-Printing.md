Few hints printing in multi color:

- `--prepend-gcode=...` and `--layer-gcode=...` are available to ease multi-color printing (available since 0.2.3)

## Prepend Gcode
`--prepend-gcode=...` gets added to your existing `start_gcode`, ideal to set mixing ratio or select an extruder, like
```
% print3r --printer=asthar-k-2-e3 "--prepend-gcode=M165 A0 B0 C1" --scad --fill-density=0 print 'cube(20)'
```
given you have 3 extruders in mixing mode like with Diamond Hotend and just print with filament #3 (C), printing a hollow cube.

## Layer Gcode
Following variables are available (for `--slicer=cura` only, other slicer support follows), which can be used `${variable}` then:

Layer:
- `layer_relative`: fades 0..1
- `layer_percent`: fades 0..100
- `layer_total`: defines absolute count of layers
- `layer_current`: current absolute layer

and for sake of simplicity, additionally:

2 colors with 2 phases:
- `a2`: fades 1..0 (bottom)
- `b2`: fades 0..1 (top)

3 colors with 3 phases:
- `a33`: fades 1..0 first 1/2 (bottom)
- `b33`: fades 0..1..0 (middle)
- `c33`: fades 0..1 second 1/2 (top)

3 colors with 4 phases:
- `a34`: fades 1..0..0..1 (bottom & top)
- `b34`: fades 0..1..0..0 (lower 1/3)
- `c34`: fades 0..0..1..0 (upper 1/3)

### Examples
```
% print3r --printer=ashtar-k-2-e3 --slice=cura "--layer-gcode=M165 A${a2} B{$b2} C0" --scad --fill-density=0 print 'cube(20)'
```
prints fading between filament #1 to #2 (A->B) hollow cube.

```
% print3r --printer=ashtar-k-2-e3 --slicer=cura "--layer-gcode=M165 A${a33} B{$b33} C${c33}" --scad --fill-density=0 print 'cube(20)'
```

prints color A -> B -> C hollow cube.

See [examples with photos at spiritdude.wordpress.com](https://spiritdude.wordpress.com/2019/04/11/3d-printing-ashtar-k-2-with-diamond-hotend-multi-color-with-ramps-1-4/) using this feature.
