# Adafruit GFX MSP430

Fork of [Adafruit_GFX 2.0.0](https://github.com/adafruit/Adafruit-GFX-Library)
for **MSP430 + Energia (GCC 4.6.3)**. API, fonts, examples and all other
documentation are unchanged: see [README-upstream.md](README-upstream.md).

## Changes

| File | Change | Why |
| --- | --- | --- |
| `.h` `.cpp` | `static uint8_t glyphColumn(uint8_t c, uint8_t i)` added | the 5x8 font is `static` in `glcdfont.c`, a driver cannot read it |
| `.h` | `drawChar()` (both overloads) made `virtual` | A driver can never replace the glyph loop |
| `.h` | `#define ADAFRUIT_GFX_MSP430_PATCHED 1` | Marker a driver can test to enable its fast path |
| `.h` | BusIO includes removed | `<Adafruit_I2CDevice.h>` needs C++11 and is not used here |
| `.h` | virtual destructor skipped on `ENERGIA_ARCH_MSP430` | `Print` declares `operator delete` private |
| `.h` | `[[gnu::always_inline]]` -> `__attribute__((always_inline)) inline` | scoped attributes are GCC 4.8 |
| `.h` `.cpp` | `decoderState` / `decoderBuffer`: no in-class initialisers | NSDMI is GCC 4.7 |
| `.cpp` | `nullptr` -> `NULL`, `__builtin_bswap16` -> manual swap | C++11/GCC 4.8 features |
| `.h` | `GFXcanvas*` copy ctor/assignment: `= delete` -> private undeclared | `= delete` is C++11: 6 warnings per TU on the GCC 4.6 default (`gnu++98`) |
| `.cpp` | classic charset remap guard: `if (!_cp437 && (c >= 176) && (c < 255)) c++;` | with `cp437(false)` char 255 became glyph 256, i.e. `font[1280..1284]`, 5 bytes past the 1280-byte array (upstream bug) |

The first three rows are functional (they give a parallel-bus driver text at
145 us/char instead of 1187 us). The rest only make 2.0.0 compile on GCC 4.6.

`Adafruit_SPITFT.*`, `Adafruit_GrayOLED.*`, `Adafruit_SPITFT_Macros.h` and
`arch/` were removed.

## Usage

```ini
lib_deps = https://github.com/InitialChris/Adafruit-GFX-MSP430#msp430-2.0.0
```

Requires an MSP430/Energia environment and `-std=gnu++0x`.
.

## License

BSD as upstream; original copyright and `license.txt` unchanged.
