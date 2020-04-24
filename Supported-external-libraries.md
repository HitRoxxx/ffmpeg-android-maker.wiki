Currently the ffmpeg-android-maker supports only external libraries in the table below. The script automatically downloads their source code and builds according to specified [script arguments](https://github.com/Javernaut/ffmpeg-android-maker/wiki/Available-script-arguments).

| Library name | Flag to enable | Notes |
| :---:  | :---: | --- |
| [libdav1d](https://code.videolan.org/videolan/dav1d) | **&#8209;&#8209;enable&#8209;libdav1d** or **&#8209;dav1d** | Uses Meson build system. Certain versions of Meson can't build the library for reasons. `0.52.1` and `0.53.2` are ok. 