The script can be executed without any arguments. In this case the FFmpeg 4.2.1 will be used.

However, it is possible to manually set the the version of FFmpeg to use. Be aware that the script supports FFmpeg 4.1+ only.

For overriding the version you may pass one additional argument to the ffmpeg-android-maker.sh. There are 3 options.

## 1. Tar archive of a particular release

The script can download an archive with the source code of a particular FFmpeg release. Those archives are usually available on [this page](http://ffmpeg.org/download.html). By default, the script downloads an archive of FFmpeg 4.2.1. The uncompressed archive is kept across different executions of the script, so the archive for the same version is downloaded only once. 
This approach is equivalent to the git tag option, but is faster, since the git repo isn't cloned.

Example:

`./ffmpeg-android-maker.sh --source-tar=4.2`

## 2. Git Tag

You can set a particular tag of the FFmpeg's git repository. Tags are listed [here](https://git.ffmpeg.org/gitweb/ffmpeg.git/tags). The script will clone the git repo (if needed), checkout the specified tag and use it for compilation. The repository is kept across different executions of the script, so the cloning occurs only once. 

And here is an example:

`./ffmpeg-android-maker.sh --source-git-tag=n4.1.4`

## 3. Git Branch

You can set a particular branch of the FFmpeg's git repository. Branches are listed [here](https://git.ffmpeg.org/gitweb/ffmpeg.git/heads). The script will clone the git repo (if needed), checkout the specified branch, pull its latest changes and use that state for compilation. The repository is kept across different executions of the script, so the cloning occurs only once. 

It works like this:

`./ffmpeg-android-maker.sh --source-git-branch=release/4.2`

or

`./ffmpeg-android-maker.sh --source-git-branch=master`