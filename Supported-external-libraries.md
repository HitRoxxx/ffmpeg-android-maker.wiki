Currently the ffmpeg-android-maker supports only external libraries from the table below. The script automatically downloads their source code and builds according to specified [script arguments](https://github.com/Javernaut/ffmpeg-android-maker/wiki/Available-script-arguments).

External libraries don't depend on each other. You are free to enable only those you actually need.

| Library name | Flag to enable | Notes |
| :---:  | :---: | --- |
|[libaom](https://aomedia.googlesource.com/aom)| **&#8209;&#8209;enable&#8209;libaom** or **&#8209;aom**|The encoder in this library requires Android API at least 18 to be compiled (**&#8209;android=18**). The decoder can be built without this argument (the fallback is API 16).|
|[libdav1d](https://code.videolan.org/videolan/dav1d)|**&#8209;&#8209;enable&#8209;libdav1d** or **&#8209;dav1d**|Uses Meson build system. Certain versions of Meson can't build the library for reasons. `0.52.1` and `0.53.2` are ok.<br/>Also this library requires `nasm` >= 2.14 and `ninja` >= 1.9.<br/>If installing all necessary software is an issue for you check out the [Docker support](https://github.com/Javernaut/ffmpeg-android-maker/wiki/Docker-support) page.|
|[libmp3lame](https://lame.sourceforge.io)|**&#8209;&#8209;enable&#8209;libmp3lame** or **&#8209;mp3lame** or **&#8209;lame**|
|[libopus](http://opus-codec.org)|**&#8209;&#8209;enable&#8209;libopus** or **&#8209;opus**|
|[libspeex](https://www.speex.org)|**&#8209;&#8209;enable&#8209;libspeex** or **&#8209;speex**|
|[libtwolame](http://www.twolame.org)|**&#8209;&#8209;enable&#8209;libtwolame** or **&#8209;twolame**|Currently without libsndfile dependency|
|[libwavpack](http://www.wavpack.com)|**&#8209;&#8209;enable&#8209;libwavpack** or **&#8209;wavpack**|
