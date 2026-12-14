# Unbound with HTTP/2 and QUIC for Comfast CF-WR632AX

Docker container for building Unbound with HTTP/2 and QUIC support for the Comfast CF-WR632AX, including all required dependencies.

**Target**

* Comfast CF-WR632AX
* OpenWrt 25.12.6
* MediaTek Filogic
* AArch64 / musl

**Components**

| Name    | Version |
|---------|---------|
| OpenSSL | 3.5.9   |
| nghttp2 | 1.70.0  |
| nghttp3 | 1.19.0  |
| ngtcp2  | 1.15.0  |
| expat   | 2.8.4   |
| Unbound | 1.26.2  |

**Requirements**

* Docker (if you want to build with it)
* Disk space ~2 GB (~440 MB Image + ~1.5 GB Volume)

**Result**

* Fully statically linked Unbound executable
* HTTP/2 support
* DNS-over-QUIC support
* OpenSSL 3.5 provides the QUIC TLS API used by ngtcp2.

**Steps**

0. Check compatibility (on the router)
```
ssh root@192.168.1.1
cat /etc/os-release | grep OPENWRT_RELEASE
echo
apk list --installed |
  grep -Ei 'openssl3|nghttp2|nghttp3|ngtcp2|expat|unbound' |
  grep 'lib' |
  cut -d' ' -f1 |
  awk -F'-' 'BEGIN { printf "%-12s %s\n", "LIB", "VERSION" }
    {
      ver = ($NF ~ /^r[0-9]+$/) ? $(NF-1) : $NF
      printf "%-12s %s\n", $1, ver
    }'
exit
```
Example output:
```
OPENWRT_RELEASE="OpenWrt 25.12.6 r33311-981c978eff"

LIB          VERSION
libexpat     2.8.4
libnghttp2   1.70.0
libngtcp2    1.15.0
libopenssl3  3.5.9
libunbound   1.26.2
```
If the versions differ, replace them in _build.sh_ file as follows (_NGHTTP3_VERSION_ compiled statically, skip it):
```
SDK_VERSION="25.12.6"

OPENSSL_VERSION="3.5.9"
NGHTTP2_VERSION="1.70.0"
NGTCP2_VERSION="1.15.0"
EXPAT_VERSION="2.8.4"
UNBOUND_VERSION="1.26.2"
```
1. Install [Docker](https://docs.docker.com/engine/install/debian) (if you want to build with it and it is not already installed)
2. Install [git](https://git-scm.com/) (if not already installed)
3. Install Unbound on OpenWrt (if not already installed)
```
ssh root@192.168.1.1
apk add unbound-daemon
exit
```
4. Clone the repository
```
git clone https://github.com/nouai/unbound-builder.git
cd unbound-builder
chmod 777 output
```
5. Build

    5.A. Build the image and run the container (if you want to build with Docker. Otherwise, see 5.B)
    ```
    docker compose build
    docker compose up
    ```

    5.B. Build without Docker container (as super user)
    ```
    chown root:root ./build.sh
    chmod +x ./build.sh
    ./build.sh
    ```

6. Copy `unbound-1.26.2-aarch64-static` to the target device (Comfast CF-RW632AX)

    6.A. If built with Docker
    ```
    scp -O output/unbound-1.26.2-aarch64-static root@192.168.1.1:/tmp/unbound-doh
    
    # Optional: copy doqclient to test 0-RTT
    scp -O output/doqclient-1.26.2-aarch64-static root@192.168.1.1:/tmp/doqclient
    ```
    6.B. Otherwise
    ```
    scp -O /workspace/openwrt-build/unbound-1.26.2-aarch64-static root@192.168.1.1:/tmp/unbound-doh
    
    # Optional: copy doqclient to test 0-RTT
    scp -O /workspace/openwrt-build/doqclient-1.26.2-aarch64-static root@192.168.1.1:/tmp/doqclient
    ```
7. SSH to the target device
```
ssh root@192.168.1.1
```
8. Prepare executable
```
cd /tmp
chown root:root unbound-doh
chmod +x unbound-doh

# Optional
chown root:root doqclient
chmod +x doqclient
```
9. Update Unbound directory in unbound.conf
```
server:
    directory: "/etc/unbound"
```
10. Test Unbound with your config
```
/etc/init.d/unbound stop
./unbound-doh -c /etc/unbound/unbound.conf
```
11. Replace the Unbound executable
```
kill $(pgrep -f unbound-doh)
mv /tmp/unbound-doh /usr/sbin/unbound
/etc/init.d/unbound start
```
12. (Optional) Test 0-RTT with doqclient
```
rm /tmp/doq-transport.bin /tmp/doq-session.bin
./doqclient -v -s 127.0.0.1 -x /tmp/doq-transport.bin -y /tmp/doq-session.bin example.com A IN 2>&1 | tee /tmp/doq-first.log
./doqclient -v -s 127.0.0.1 -x /tmp/doq-transport.bin -y /tmp/doq-session.bin example.com A IN 2>&1 | tee /tmp/doq-second.log
less /tmp/doq-second.log | grep early
```
Expected:
```
libngtcp2: I00000071 0xcb2e189dd4bb18e4435c80cfdfe29d30 con discarding early key
[1797272597] doqclient[11901:0] notice: early data was accepted by the server
```
13. (Optional) Cleanup
```
rm /tmp/doq-transport.bin /tmp/doq-session.bin
rm /tmp/doqclient
```
