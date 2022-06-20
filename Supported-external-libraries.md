Currently the ffmpeg-android-maker supports only external libraries from the table below. The script automatically downloads their source code and builds according to specified [script arguments](https://github.com/Javernaut/ffmpeg-android-maker/wiki/Available-script-arguments).

External libraries don't depend on each other. You are free to enable only those you actually need.

| Library name | Flag to enable | GPL | Notes |
| :---:  | :---: | :---: | --- |
|[libaom](https://aomedia.googlesource.com/aom)| **&#8209;&#8209;enable&#8209;libaom** or **&#8209;aom**|No|The encoder in this library requires Android API at least 18 to be compiled (**&#8209;android=18**). The decoder can be built with this argument set to 16.|
|[libbluray](https://www.videolan.org/developers/libbluray.html)| **&#8209;&#8209;enable&#8209;libbluray** or **&#8209;bluray**|No|Since the proper dependency management isn't yet implemented, in order to properly build this lib you need to add **&#8209;freetype** arg and it should come **before** the **&#8209;bluray**|
|[libdav1d](https://code.videolan.org/videolan/dav1d)|**&#8209;&#8209;enable&#8209;libdav1d** or **&#8209;dav1d**|No|Uses Meson build system. Certain versions of Meson can't build the library for reasons. `0.52.1` and `0.53.2` are ok.<br/>Also this library requires `nasm` >= 2.14 and `ninja` >= 1.9.<br/>If installing all necessary software is an issue for you check out the [Docker support](https://github.com/Javernaut/ffmpeg-android-maker/wiki/Docker-support) page.|
|[libfreetype](https://www.freetype.org)|**&#8209;&#8209;enable&#8209;libfreetype** or **&#8209;freetype**|No|
|[libfribidi](https://github.com/fribidi/fribidi)|**&#8209;&#8209;enable&#8209;libfribidi** or **&#8209;fribidi**|No|
|[libmp3lame](https://lame.sourceforge.io)|**&#8209;&#8209;enable&#8209;libmp3lame** or **&#8209;mp3lame** or **&#8209;lame**|No|
|[libopus](http://opus-codec.org)|**&#8209;&#8209;enable&#8209;libopus** or **&#8209;opus**|No|
|[libspeex](https://www.speex.org)|**&#8209;&#8209;enable&#8209;libspeex** or **&#8209;speex**|No|
|[libtwolame](http://www.twolame.org)|**&#8209;&#8209;enable&#8209;libtwolame** or **&#8209;twolame**|No|Currently without libsndfile dependency.|
|[libvpx](https://chromium.googlesource.com/webm/libvpx)|**&#8209;&#8209;enable&#8209;libvpx** or **&#8209;vpx**|No|The FFmpeg itself supports decoders for VP8 and VP9 and they both have higher priority than libvpx_vp8 and libvpx_vp9. If native vp8 and vp9 aren't needed at all, then they can be disabled with `--disable-decoder=vp8` and `--disable-decoder=vp9` flags for FFMpeg's configure script. When LLVM is used for compilation the **&#8209;android=21** flag is required.|
|[libwavpack](http://www.wavpack.com)|**&#8209;&#8209;enable&#8209;libwavpack** or **&#8209;wavpack**|No|
|[libwebp](https://chromium.googlesource.com/webm/libwebp)|**&#8209;&#8209;enable&#8209;libwebp** or **&#8209;webp**|No, [but](https://www.webmproject.org/license/software/)|
|[libx264](https://www.videolan.org/developers/x264.html)|**&#8209;&#8209;enable&#8209;libx264** or **&#8209;x264**|Yes|Enabling this library causes the output binaries and shared libraries of FFmpeg to be under GPL 2 license.|

To enable multiple supported external libraries (from the table above) you can add:

| Flag | Meaning |
| ---  | --- |
|**&#8209;&#8209;enable&#8209;all&#8209;free** or **&#8209;all&#8209;free**|Enables all supported **free** libraries that don't change the license of result binaries. It remains LGPL 2.1.|
|**&#8209;&#8209;enable&#8209;all&#8209;gpl** or **&#8209;all&#8209;gpl**|Enables all supported libraries that **do** change the license of result binaries to GPL 2 or greater.|
