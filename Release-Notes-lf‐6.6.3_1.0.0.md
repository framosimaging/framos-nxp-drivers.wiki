## Supported sensors, platforms & related FPAs, GMSL

Supported FPA on i.MX 8M Plus EVK platform: **FPA-A/NDK**

| Framos Sensor module  | i.MX 8M Plus EVK platform | GMSL supported |
|-----------------------|---------------------------|----------------|
| IMX662                |             +             |        +       |
| IMX676                |             +             |        +       |
| IMX678                |             +             |        +       |
| IMX900                |             +             |        +       |

## Driver features

|Supported Features           |IMX662|IMX676|IMX678|IMX900|
|-----------------------------|------|------|------|------|
|Gain(Analog/Digital)         |+     |+     |+     |+     |
|Frame Rate                   |+     |+     |+     |+     |
|Exposure                     |+     |+     |+     |+     |
|Black Level                  |+     |+     |+     |+     |
|Test Pattern                 |+     |+     |+     |+     |
|Data Rate                    |+     |+     |+     |+     |
|Master/Master Synchronization|+     |+     |+     |/     |
|Master/Slave Synchronization |-     |-     |-     |+     |
|*Fast Trigger Mode           |/     |/     |/     |+     |
|*Sequential Trigger Mode     |/     |/     |/     |+     |
|HDR                          |-     |-     |-     |-     |


**+** supported on sensor and implemented in driver

**-** supported on sensor but not implemented in driver

**/** not supported on sensor

*Fast Trigger Mode & *Sequential Trigger Mode - require an external XTRIG signal from, for example, a function generator, etc


## Implemented resolutions, frame rate, number of MIPI CSI lanes and bpp


**IMX662**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- |
| 0    | 1920x1080  | FULL-PIX        | 90.00            | 60.00            |
| 1    | 1280x720   | CROP            | 90.00            | 60.00            |
| 2    | 940x540    | BINNING         | -                | 90.00            |
| 3    | 640x480    | BINNING + ROI   | -                | 90.00            |


**IMX676**

| MODE | RESOLUTION | MOD-DESCRIPTION       | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------------- | ---------------- | ---------------- |
| 0    | 3552x3556  | CROP (NXP LIMITATION) | 37.37            | 18.68            |
| 1    | 3552x2160  | CROP                  | 52.97            | 26.49            |
| 2    | 1776x1778  | BINNING H2V2          | -                | 32.59            |
| 3    | 1768x1080  | BINNING H2V2 + CROP   | -                | 40.35            |


**IMX678**

| MODE | RESOLUTION | MOD-DESCRIPTION | FPS -  4lane/10b | FPS -  4lane/12b |
| ---- | ---------- | --------------- | ---------------- | ---------------- |
| 0    | 3856x2180  | FULL_PIX        | 30.00            | 30.00            |
| 1    | 1920x1080  | BINNING H2V2    | -                | 30.00            |


**IMX900**

| MODE | RESOLUTION | MOD-DESCRIPTION              | FPS - 4lane/10b | FPS - 4lane/12b |
| ---- | ---------- | ---------------------------- | --------------- | --------------- |
| 0    | 2048x1536  | FULL-PIX                     | 113.74          | 72.07           |
| 1    | 1920x1080  | CROP                         | 155.16          | 100.02          |
| 2    | 1024x768   | SUBSAMPLING 1/2 (COLOR)      | 215.86          | 136.61          |
| 3    | 1024x768   | SUBSAMPLING 1/2 (MONOCHROME) | 330.53          | 249.43          |
| 4    | 2048x154   | SUBSAMPLING 1/10             | 617.70          | 452.50          |
| 5    | 1008x704   | BINNING + CROP (MONOCHROME)  | 348.63          | 264.04          |



## Known limitations and issues
- 2-lane mode not implemented in driver and device tree
- i.MX 8M Plus does not support 8bpp modes
- 60 fps limitation when streaming with ISP (also 30 fps limitation in dual mode and 1920 *1080)
- I2C errors occur from time to time (they are more common when using GMSL or dual) - retries implemented

## Notes
