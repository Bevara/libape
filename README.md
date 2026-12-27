# libape
This filter decodes Monkey's Audio files (.ape, versions 3.93 to 3.99, all compression levels), mono or stereo, to 16-bit sound, with the Monkey's Audio SDK. The sound leaves as it is decoded. Files of 24 bits lose their last 8. Later versions of the format (32 bits, more than two channels) are not supported.

## Credits

* [Monkey's Audio](https://www.monkeysaudio.com/) decodes the file. The format and its codec are by Matthew T. Ashland; the [port](https://github.com/fernandotcl/monkeys-audio) used here is by Frank Klemm, SuperMMX and Fernando Tarlá Cardoso Lemos. Licence: its own, see [LICENCE](LICENCE).
* [GPAC](https://github.com/gpac/gpac), by Telecom Paris, is the framework of the filter. Licence: LGPL 2.1 or later.

## Requirements

[CMake](https://cmake.org/) is used as a build system. To install it, follow
[Debian build instructions](developing_in_debian.md).

[Emscripten SDK](https://emscripten.org/) is required for building
WebAssembly artifacts. To install it, follow the
[Download and Install](https://emscripten.org/docs/getting_started/downloads.html)
guide:

```bash
cd $OPT

# Get the emsdk repo.
git clone https://github.com/emscripten-core/emsdk.git

# Enter that directory.
cd emsdk

# Download and install the latest SDK tools.
./emsdk install latest

# Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
./emsdk activate latest
```

## Building the accessor

```bash
# Setup EMSDK and other environment variables. In practice EMSDK is set to be
# $OPT/emsdk.
source $OPT/emsdk/emsdk_env.sh

# Assuming you are in the root level of the cloned repo :
emcmake cmake .
emmake make
```

Once built, you can use and distribute libape_1.wasm with your universal tags.

## Documentation

For more details, please visit our documentation at https://bevara.com/documentation/develop/.
