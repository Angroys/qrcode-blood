# qrcode-blood: a port of the Python library qrcode in Blood

qrcode-blood is an independent port of part of the Python library [qrcode](https://github.com/lincolnloop/python-qrcode) 8.3.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: QR codes. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/graphics.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`QRCode` with `add_data`, `make`, `best_fit`, `get_matrix` and the options for version, error correction, mask and border

**Limits:** Gives the matrix only: no images and no text output. `add_data` takes text and bytes, but no `QRData`.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/qrcode-blood.git
cd qrcode-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("qrcode")
```

## Tests

4 tests in Blood, and 217 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| A link of 50 characters | 4.23 | 0.177 | 24 times faster |
| A text of 900 characters | 73.5 | 3.15 | 23 times faster |
| One letter, with a given mask | 0.236 | 0.0244 | 9.7 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can qrcode-blood replace the Python library qrcode?

Only for the part it covers: `QRCode` with `add_data`, `make`, `best_fit`, `get_matrix` and the options for version, error correction, mask and border. Gives the matrix only: no images and no text output. `add_data` takes text and bytes, but no `QRData`. For input it does not cover it stops with an error. You build it yourself, and importing qrcode still loads the original.

### Is qrcode-blood faster than qrcode?

In the main task (A link of 50 characters) this project measured 4.23 ms for the original and 0.177 ms for the Blood version, which is 24 times faster. No measured task was slower.

### Does qrcode-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
