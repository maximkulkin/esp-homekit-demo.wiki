Here is build setup that I use. Note that you need Docker, python2.7 and python `pip` tool installed.

1. Create an empty directory and change into it.
2. Create a file `esp-sdk-dockerfile` with following content:
```Docker
FROM ubuntu:20.04 as builder

RUN groupadd -g 1000 docker && useradd docker -u 1000 -g 1000 -s /bin/bash -d /build
RUN mkdir /build && chown docker:docker /build

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && apt-get install -y \
  make unrar-free autoconf automake libtool gcc g++ gperf \
  flex bison texinfo gawk ncurses-dev libexpat-dev python3-dev python3 python3-serial \
  sed git unzip bash help2man wget bzip2 libtool-bin

# Manually download some dependent packages as builtin URLs are not working
RUN su docker -c " \
    wget -P /build https://libisl.sourceforge.io/isl-0.14.tar.bz2 ; \
    wget -P /build https://github.com/libexpat/libexpat/releases/download/R_2_1_0/expat-2.1.0.tar.gz ; \
"
# Checkout main source code
RUN su docker -c " \
    git clone --recursive https://github.com/pfalcon/esp-open-sdk.git /build/esp-open-sdk ; \
"
COPY crosstool-NG-configure.patch /build
# Patch source code to make it work on newer Linux version
RUN su docker -c " \
    cd /build/esp-open-sdk ; \
    patch -p1 < /build/crosstool-NG-configure.patch ; \
    echo CT_LOCAL_TARBALLS_DIR=/build >> crosstool-config-overrides ; \
    echo CT_DEBUG_gdb=n >> crosstool-config-overrides ; \
    cd esptool ; \
    git checkout v1.3 ; \
"

# Build code
RUN su docker -c "cd /build/esp-open-sdk && make STANDALONE=n"


FROM ubuntu:20.04

RUN DEBIAN_FRONTEND=noninteractive apt update && \
    DEBIAN_FRONTEND=noninteractive apt install -y make python3 python3-serial

COPY --from=builder /build/esp-open-sdk/xtensa-lx106-elf /opt/xtensa-lx106-elf
ENV PATH /opt/xtensa-lx106-elf/bin:$PATH
```
3. Create a file `crosstool-NG-configure.patch` with following content:
```patch
diff --git a/crosstool-NG/configure.ac b/crosstool-NG/configure.ac
index 5d512fe8..bf9c30f3 100644
--- a/crosstool-NG/configure.ac
+++ b/crosstool-NG/configure.ac
@@ -190,7 +190,7 @@ AC_CACHE_VAL([ac_cv_path__BASH],
 AC_CACHE_CHECK([for bash >= 3.1], [ac_cv_path__BASH],
     [AC_PATH_PROGS_FEATURE_CHECK([_BASH], [bash],
         [[_BASH_ver=$($ac_path__BASH --version 2>&1 \
-                     |$EGREP '^GNU bash, version (3\.[1-9]|4)')
+                     |$EGREP '^GNU bash, version (3\.[1-9]|[4-9])')
           test -n "$_BASH_ver" && ac_cv_path__BASH=$ac_path__BASH ac_path__BASH_found=:]],
         [AC_MSG_RESULT([no])
          AC_MSG_ERROR([could not find bash >= 3.1])])])
```
4. Create a file `esp-rtos-dockerfile` with following content:
```Docker
FROM ubuntu:20.04 as builder

RUN apt-get update && apt-get install -y git

RUN git clone --recursive https://github.com/Superhouse/esp-open-rtos.git /opt/esp-open-rtos


FROM esp-sdk:latest

RUN apt-get update && apt-get install -y python3 python-is-python3

COPY --from=builder /opt/esp-open-rtos /opt/esp-open-rtos

ENV SDK_PATH /opt/esp-open-rtos
```
5. Build `esp-sdk` Docker container:
```shell
docker build . -f esp-sdk-dockerfile -t esp-sdk
```
6. Build `esp-rtos` Docker container:
```shell
docker build . -f esp-rtos-dockerfile -t esp-rtos
```
7. Clone `esp-open-rtos` repository:
```shell
git clone --recursive https://github.com/SuperHouse/esp-open-rtos.git
```
8. Install esptool.py:
```shell
pip install esptool
```
9. Clone `esp-homekit-demo` repository:
```shell
git clone --recursive https://github.com/maximkulkin/esp-homekit-demo.git
```
10. Setup enviroment variables:
```shell
export SDK_PATH="$(pwd)/esp-open-rtos"
export ESPPORT=/dev/tty.SLAB_USBtoUART
```
To find out what is the name of your USB device to put to ESPPORT environment variable, first do `ls /dev/tty.*` before you connect your ESP8266 to USB, then do same command after you have connected it to USB and notice which new device has appeared.

11. Copy wifi.h.sample -> wifi.h and edit it with correct WiFi SSID and password.
12. [Configure settings](https://github.com/maximkulkin/esp-homekit-demo/wiki/Configuration)
13. To build an example", first change into `esp-homekit-demo` directory (into it's root directory:
```shell
cd esp-homekit-demo
```
Then build example you want (e.g. `sonoff_basic`) by running
```shell
docker run -it --rm -v "$(pwd)":/project -w /project esp-rtos make -C examples/sonoff_basic all
```
Then flash it (and optionally immediately run monitor)
```shell
make -C examples/sonoff_basic flash monitor
```
NOTE: personally I do a lot of stuff in Docker containers, so I have following helper function in my ~/.bashrc:
```shell
docker-run() {
  docker run -it --rm -v "$(pwd)":/project -w /project "$@"
}
```
Then, to run a container I just do
```shell
docker-run esp-rtos make -C examples/sonoff_basic all
```
