# MPLAB® Harmony 3 Device Family Support

The following tables summarize which MPLAB® Harmony 3 repositories contain
support for each supported Microchip® 32-bit device family.  Refer to the
read-me file and associated release notes for each individual repository for
additional details.

## Device and Hardware Support

The following packages provide basic device and peripheral configuration support
and support for Microchip® hardware development tools and boards.

<!-- Order of Columns:
| Device Family       | MPLAB X | at92bootstrap | bsp | dev_packs | core  | csp |
-->

| **Device Family**   | [MPLAB X](https://www.microchip.com/mplab/mplab-x-ide) | [at91bootstrap](https://github.com/Microchip-MPLAB-Harmony/at91bootstrap) | [bsp](https://github.com/Microchip-MPLAB-Harmony/bsp) | [dev_packs](https://github.com/Microchip-MPLAB-Harmony/dev_packs) | [core](https://github.com/Microchip-MPLAB-Harmony/core) | [csp](https://github.com/Microchip-MPLAB-Harmony/csp) |
|:---                     |  :---:  |     :---:     |:---:|   :---:   | :---: |:---:|
| SAM A5D2<sup>1</sup>    |         |      Yes      | Yes |    Yes    |  Yes  | Yes |
| SAM S70/E70/V70/V71     |   Yes   |               | Yes |    Yes    |  Yes  | Yes |
| SAM G55                 |         |               |     |           |       |     |
| SAM D5x/E5x<sup>1</sup> |   Yes   |               | Yes |    Yes    |  Yes  | Yes |
| SAM D20/D21             |   Yes   |               | Yes |    Yes    |  Yes  | Yes |
| SAM C20/C21             |   Yes   |               | Yes |    Yes    |  Yes  | Yes |
| SAM L21/L22             |         |               |     |           |       |     |
| SAM L10/L11             |         |               |     |           |       |     |
| PIC32 MZ DA<sup>1</sup> |   Yes   |               | Yes |    Yes    |  Yes  | Yes |
| PIC32 MK<sup>1</sup>    |   Yes   |               | Yes |    Yes    |  Yes  | Yes |
| PIC32 MZ EF<sup>1</sup> |   Yes   |               | Yes |    Yes    |  Yes  | Yes |
| PIC32 MX                |         |               |     |           |       |     |

<sup>1</sup> Beta Release
## Middleware Support

The following packages provide powerful middleware library stacks for the
capabilities required by today's embedded devices.

<!-- Order of Columns:
| Device Family        | audio |  bt  | crypto |  gfx  | gfx_apps | motor_control | net  |  usb  |
-->

| **Device Family** | [audio](https://github.com/Microchip-MPLAB-Harmony/audio) | [bt](https://github.com/Microchip-MPLAB-Harmony/bt) | [crypto](https://github.com/Microchip-MPLAB-Harmony/crypto) | [gfx](https://github.com/Microchip-MPLAB-Harmony/gfx) | [gfx_apps](https://github.com/Microchip-MPLAB-Harmony/gfx_apps) | [motor_control](https://github.com/Microchip-MPLAB-Harmony/motor_control) | [net](https://github.com/Microchip-MPLAB-Harmony/net) | [usb](https://github.com/Microchip-MPLAB-Harmony/usb) |
|:---                     | :---: | :---: | :---:  | :---: |  :---:   |    :---:     | :---: | :---: |
| SAM A5D2<sup>1</sup>    |       |       |  Yes   |  Yes  |   Yes    |              |  Yes  |       |
| SAM S70/E70/V70/V71     |  Yes  |  Yes  |  Yes   |  Yes  |   Yes    |     Yes      |  Yes  |  Yes  |
| SAM G55                 |       |       |        |       |          |              |       |       |
| SAM D5x/E5x<sup>1</sup> |       |       |  Yes   |  Yes  |   Yes    |              |  Yes  |  Yes  |
| SAM D20/D21             |       |       |        |       |          |              |       |  Yes  |
| SAM C20/C21             |       |       |        |  Yes  |          |     Yes      |       |       |
| SAM L21/L22             |       |       |        |       |          |              |       |       |
| SAM L10/L11             |       |       |        |       |          |              |       |       |
| PIC32 MZ DA<sup>1</sup> |       |       |        |       |          |              |       |  Yes  |
| PIC32 MK<sup>1</sup>    |       |       |        |       |          |              |       |       |
| PIC32 MZ EF<sup>1</sup> |       |       |        |       |          |              |       |  Yes  |
| PIC32 MX                |       |       |        |       |          |              |       |       |

<sup>1</sup> Beta Release