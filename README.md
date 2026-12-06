# Adafruit GFX Library ![Build Status](https://github.com/adafruit/Adafruit-GFX-Library/workflows/Arduino%20Library%20CI/badge.svg) [![Documentation](https://github.com/adafruit/ci-arduino/blob/master/assets/doxygen_badge.svg)](https://adafruit.github.io/Adafruit-GFX-Library/html/index.html)

This is the core graphics library for all our displays, providing a common set of graphics primitives (points, lines, circles, etc.). It needs to be paired with a hardware-specific library for each display device we carry (to handle the lower-level functions).

Adafruit invests time and resources providing this open source code, please support Adafruit and open-source hardware by purchasing products from Adafruit!

Written by Limor Fried/Ladyada for Adafruit Industries.
BSD license, check license.txt for more information.
All text above must be included in any redistribution.

---

## MSP430 / Energia fork (this repository)

This is **Adafruit_GFX 2.0.0** with a small set of local changes so it builds and
runs on **MSP430F5529 with Energia (GCC 4.6.3)**, and so a parallel-bus display
driver can render text quickly. Everything else is upstream code, untouched.

### Functional changes (needed by the SSD1963_16bit driver)

| File | Change | Why |
| --- | --- | --- |
| `src/Adafruit_GFX.h`, `src/Adafruit_GFX.cpp` | added `static uint8_t glyphColumn(uint8_t c, uint8_t i)` | the classic 5x8 font array is `static` inside `glcdfont.c`, so a driver cannot read a glyph column without an accessor |
| `src/Adafruit_GFX.h` | `drawChar()` (both overloads) made `virtual` | without it `print()` calls `drawChar` statically and a driver can never replace the default glyph loop |

A driver that overrides `drawChar` can then open **one address window per
glyph** and stream the whole cell into it. On a 16-bit parallel bus, where every
opened window costs ~40 us, this is the difference between 1 187 us and 145 us
per character (measured on MSP430F5529 at 25 MHz).

### Compatibility changes (GCC 4.6 / Energia core)

| File | Change | Why |
| --- | --- | --- |
| `src/Adafruit_GFX.h` | removed `#include <Adafruit_I2CDevice.h>` and `<Adafruit_SPIDevice.h>` | they belong to the external **BusIO** library and require C++11; the graphics engine does not use them |
| `src/Adafruit_GFX.h` | virtual destructor also skipped when `ENERGIA_ARCH_MSP430` is defined | `Print` declares `operator delete` private, so the virtual destructor does not compile |
| `src/Adafruit_GFX.h` | `[[gnu::always_inline]]` -> `__attribute__((always_inline)) inline` | scoped attributes are C++11/GCC 4.8 |
| `src/Adafruit_GFX.h` | `decoderState` / `decoderBuffer` declared without initialisers | non-static data member initialisers (NSDMI) are GCC 4.7 |
| `src/Adafruit_GFX.cpp` | those two members initialised in the constructor | consequence of the previous row |
| `src/Adafruit_GFX.cpp` | `nullptr` -> `NULL` (3 occurrences) | keeps the file valid without C++11 |
| `src/Adafruit_GFX.cpp` | `__builtin_bswap16(x)` -> `(uint16_t)((x >> 8) \| (x << 8))` | the builtin exists from GCC 4.8 |

### Structural change

`Adafruit_SPITFT.*`, `Adafruit_GrayOLED.*`, `Adafruit_SPITFT_Macros.h` and
`arch/` were moved to **`optional_spi_i2c/`** (outside `src/`), because they
require BusIO and are useless for a parallel-bus panel. PlatformIO only compiles
`src/`, so they are simply ignored. The Arduino/ESP build files
(`component.mk`, `CMakeLists.txt`) still reference the old paths: this fork is
meant to be consumed by PlatformIO or by copying `src/`.

### Marker for driver libraries

`src/Adafruit_GFX.h` defines:

```c
#define ADAFRUIT_GFX_MSP430_PATCHED 1
```

A driver library can test it to enable its accelerated path and fall back to the
stock, slower path when it is built against unpatched Adafruit_GFX:

```c
#if defined(ADAFRUIT_GFX_MSP430_PATCHED)
  /* one window per glyph, uses glyphColumn() */
#else
  Adafruit_GFX::drawChar(x, y, c, color, bg, size_x, size_y);
#endif
```

### Using it in a PlatformIO project

```ini
lib_deps = https://github.com/<you>/Adafruit-GFX-MSP430.git#msp430-2.0.0
```

The `ENVIRONMENT` must be an Energia/MSP430 one (e.g. `board = lpmsp430f5529`,
`framework = arduino`). `-std=gnu++0x` is required by this library and by any
driver that uses C++11 constructs.

### Keeping up with upstream

```bash
git remote add upstream https://github.com/adafruit/Adafruit-GFX-Library.git
git fetch upstream
git rebase upstream/master      # resolve conflicts only in the lines listed above
```

The changes are deliberately small (9 edits in 2 files) so a rebase is quick.

### License

BSD, as upstream. Original copyright and license text are unchanged
(`license.txt`, and the header of `src/Adafruit_GFX.cpp`); this fork adds local
modifications only.

Recent Arduino IDE releases include the Library Manager for easy installation. Otherwise, to download, click the DOWNLOAD ZIP button, uncompress and rename the uncompressed folder Adafruit_GFX. Confirm that the Adafruit_GFX folder contains src/Adafruit_GFX.cpp and src/Adafruit_GFX.h. Place the Adafruit_GFX library folder your ArduinoSketchFolder/Libraries/ folder. You may need to create the Libraries subfolder if its your first library. Restart the IDE.

**You will also need to install the latest Adafruit BusIO library.** Search for "Adafruit BusIO" in the library manager, or install by hand from https://github.com/adafruit/Adafruit_BusIO

# Useful Resources

- Image2Code: This is a handy Java GUI utility to convert a BMP file into the array code necessary to display the image with the drawBitmap function. Check out the code at ehubin's GitHub repository: https://github.com/ehubin/Adafruit-GFX-Library/tree/master/Img2Code

- drawXBitmap function: You can use the GIMP photo editor to save a .xbm file and use the array saved in the file to draw a bitmap with the drawXBitmap function. See the pull request here for more details: https://github.com/adafruit/Adafruit-GFX-Library/pull/31

- 'Fonts' folder contains bitmap fonts for use with recent (1.1 and later) Adafruit_GFX. To use a font in your Arduino sketch, \#include the corresponding .h file and pass address of GFXfont struct to setFont(). Pass NULL to revert to 'classic' fixed-space bitmap font.

- 'fontconvert' folder contains a command-line tool for converting TTF fonts to Adafruit_GFX header format.
  A browser version with identical output is at https://adafruit.github.io/Adafruit-GFX-Library/fontconvert/

- You can also use [this GFX Font Customiser tool](https://github.com/tchapi/Adafruit-GFX-Font-Customiser) (_web version [here](https://tchapi.github.io/Adafruit-GFX-Font-Customiser/)_) to customize or correct the output from [fontconvert](https://github.com/adafruit/Adafruit-GFX-Library/tree/master/fontconvert), and create fonts with only a subset of characters to optimize size.

---

### Roadmap

The PRIME DIRECTIVE is to maintain backward compatibility with existing Arduino sketches -- many are hosted elsewhere and don't track changes here, some are in print and can never be changed! This "little" library has grown organically over time and sometimes we paint ourselves into a design corner and just have to live with it or add progressively more ungainly workarounds.

**We are grateful for everyone's contributions, but pull requests for the following will NOT be merged:**

- Additional or incompatible font formats (see Prime Directive above). There are already two formats and the code is quite bloaty there as it is. This also creates liabilities for tools and documentation. What's there isn't perfect but it does the job.

- Additional or incompatible bitmap formats, for similar reasons. It's getting messy.

- Adding background color to custom fonts to erase prior screen contents. The ONLY acceptable methods are to clear the area with a filled rect, or (to avoid flicker) draw text into a GFXcanvas1 and copy to screen with drawBitmap() w/background color. This is on purpose and by design. We've discussed this. Glyphs can overlap.

- Scrolling, whether hardware- or software-based. Such implementations tend to rely on hardware-specific features (not universally available), read access to the screen's framebuffer (ditto) and/or the addition of virtual functions in GFX which them must be added in *every* subclass, of which there are many. The GFX API is largely "set" at this point and this is just a limitation we live with now.

- Please don't reformat code for the sake of reformatting code. The resulting large "visual diff" makes it impossible to untangle actual bug fixes from merely rearranged lines. clang-format will be the final arbiter.

- Please no more pentagram-drawing PRs. Any oddly-specific drawing functions can go in your own code and aren't helpful in a library context.

If you *must* have one of these features, consider creating a fork with the features required for your project...it's easy to keep synced with the upstream code.
