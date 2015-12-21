If you really start from blank (a Linux distribution), I think here are some prerequisites to compile while enabling Java. For me, on Ubuntu 15.10, it was

`sudo apt-get install automake python-dev libtool help2man gengetopt`

And when I needed to compile and enable Python, I had to add 

`sudo apt-get install python-dev`

I have included a script named compileOpenPACEForAndroid.sh to help the process of compiling OpenPACE for Android.
OpenPACE is a wonderful project with pretty good documentation. Unfortunately, I am not "comfortable" enough to get it working without any problem.
So Here is the script that worked with me on Ubuntu 15.10 and with commit a9bb766143cefd7597424c8b32ed100feba590d7 of the project

`export MAKE_STANDALONE_TOOLCHAIN="/opt/Sdk/ndk-bundle/build/tools/make-standalone-toolchain.sh"`

`export ANDROID_ARCH="arm"`

`git clone https://github.com/frankmorgner/openpace.git`

`cd openpace`

`test -x configure || autoreconf --verbose --install`

`./configure --enable-java --enable-openssl-install`

`make android`

`exit`