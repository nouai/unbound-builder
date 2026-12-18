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

* Dynamically linked Unbound executable
* Shared dependencies: OpenSSL, nghttp2, nghttp3, ngtcp2 and expat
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
libnghttp3   1.11.0
libngtcp2    1.15.0
libopenssl3  3.5.9
libunbound   1.26.2
```
If the versions differ, replace them in _build.sh_ file as follows:
```
SDK_VERSION="25.12.6"

OPENSSL_VERSION="3.5.9"
NGHTTP2_VERSION="1.70.0"
NGHTTP3_VERSION="1.11.0"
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

6. Copy `unbound-1.26.2-aarch64` to the target device (Comfast CF-RW632AX)

    6.A. If built with Docker
    ```
    scp -O output/unbound-1.26.2-aarch64 root@192.168.1.1:/tmp/unbound-doh
    
    # Optional: copy doqclient to test 0-RTT
    scp -O output/doqclient-1.26.2-aarch64 root@192.168.1.1:/tmp/doqclient
    ```
    6.B. Otherwise
    ```
    scp -O /workspace/openwrt-build/unbound-1.26.2-aarch64 root@192.168.1.1:/tmp/unbound-doh
    
    # Optional: copy doqclient to test 0-RTT
    scp -O /workspace/openwrt-build/doqclient-1.26.2-aarch64 root@192.168.1.1:/tmp/doqclient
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
#######################################################
## QUIC forwarding + Recursive DNS resolver fallback ##
#######################################################

server:
    directory: "/etc/unbound"

    username: "unbound"
    chroot: ""

    # IPv4 config covered (search for IPv6 if you need it)
    interface: 127.0.0.1
    #interface: 192.168.1.1  # LAN listener
    port: 5533
    interface: 127.0.0.1@853
    quic-port: 853

    do-ip4: yes
    do-ip6: no
    do-udp: yes
    do-tcp: yes

    # Root recursion (Required for recursive DNS resolver)
    root-hints: "/etc/unbound/root.hints"
    auto-trust-anchor-file: "/var/lib/unbound/root.key"
 
    # Path to CA certificates bundle (Required for upstream TLS/QUIC verification)
    tls-cert-bundle: "/etc/ssl/certs/ca-certificates.crt"

    # Private key and certificate (shared by DoQ, DoT, and DoH)
    # The TLS certificate must include IPs from interface field values
    # as an IP Subject Alternative Name (SAN).
    tls-service-key: "/etc/uhttpd.key"
    tls-service-pem: "/etc/uhttpd.crt"

    # Disable RTT bias to load-balance randomly / round-robin across all forwarders
    fast-server-num: 2

    # Enable round-robin selection among equal-cost choices
    fast-server-permil: 500

    # Rotate order of RRsets in answers returned to local clients
    rrset-roundrobin: yes

    # Security
    qname-minimisation: yes
    harden-dnssec-stripped: yes
    harden-referral-path: yes
    harden-glue: yes
    hide-identity: yes
    hide-version: yes
    use-caps-for-id: no
#    do-not-query-localhost: no

    # Prevent DNS Rebinding attacks
    private-address: 192.168.0.0/16
    private-address: 169.254.0.0/16
    private-address: 172.16.0.0/12
    private-address: 10.0.0.0/8

    # --- Cache (Recursive Needs) ---
    # With recursion, you want to store more entries to avoid 
    # re-doing the full iterative lookup chain.
    msg-cache-size: 64m
    rrset-cache-size: 128m
    key-cache-size: 16m

    # --- Performance & Recursion ---
    num-threads: 2
    # Use as many outgoing ports as possible to parallelize queries
    outgoing-range: 450
    num-queries-per-thread: 225
    
    # Ensure these remain enabled to offset the "hardening" latency
    prefetch: yes
    prefetch-key: yes
    
    # --- Buffers ---
    so-rcvbuf: 4m
    so-sndbuf: 4m
    edns-buffer-size: 1232
    quic-size: 8m

    # --- TTL & Expiry ---
    # Relax min-ttl slightly; aggressive caching can break DNSSEC validation
    cache-min-ttl: 60
    cache-max-ttl: 86400
    serve-expired: yes
    # In case of outage serve expired for 1 week
    serve-expired-ttl: 604800

    # Access control
    #access-control: 192.168.1.0/24 allow # LAN access
    access-control: 127.0.0.0/8 allow
    access-control: 0.0.0.0/0 refuse

    # --- Logging ---
    verbosity: 1
    use-syslog: yes
    log-queries: no
    log-replies: no
    #logfile: "/tmp/unbound.log"

    extended-statistics: yes
    statistics-interval: 86400
    statistics-cumulative: yes

    # RFC 9462 DDR: advertise local encrypted DNS (if you use dnscrypt-proxy for DoH)
    #local-zone: "_dns.resolver.arpa." static
    #local-data: "_dns.resolver.arpa. 60 IN SVCB 1 openwrt.lan. alpn=h2 dohpath=/dns-query{?dns}"

    # LAN (you can add local domain names for addresses here)
    #local-zone: "lan." static
    #local-data: "openwrt.lan. IN A 192.168.1.1"   # Itself in local domain
    #local-data: "padavan.lan. IN A 192.168.2.1"   # Padavan router

forward-zone:
    name: "."
    # Force encrypted upstream connections
    forward-tls-upstream: yes
    forward-first: yes # Fall back to direct root resolution if upstream is unreachable

    # Quad9 - don't store your IP or log
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net

    # Cloudflare - log your DNS query for 25 hours then deleted
    forward-addr: 1.1.1.1@853#one.one.one.one
    forward-addr: 1.0.0.1@853#one.one.one.one

    # Google - keep your DNS query forever
    #forward-addr: 8.8.8.8@853#dns.google
    #forward-addr: 8.8.4.4@853#dns.google
```
10. Add dnsmasq -> Unbound forwarding in Network -> DNS -> Forwards
```
127.0.0.1#5533
/lan/127.0.0.1#5533
/_dns.resolver.arpa/127.0.0.1#5533
```
11. Test Unbound with your config
```
/etc/init.d/unbound stop
./unbound-doh -c /etc/unbound/unbound.conf
```
12. Replace the Unbound executable
```
kill $(pgrep -f unbound-doh)
mv /tmp/unbound-doh /usr/sbin/unbound
/etc/init.d/unbound start
```
13. (Optional) Test 0-RTT with doqclient
```
rm /tmp/doq-transport.bin /tmp/doq-session.bin
/tmp/doqclient -v -s 127.0.0.1 -x /tmp/doq-transport.bin -y /tmp/doq-session.bin example.com A IN 2>&1 | tee /tmp/doq-first.log
/tmp/doqclient -v -s 127.0.0.1 -x /tmp/doq-transport.bin -y /tmp/doq-session.bin example.com A IN 2>&1 | tee /tmp/doq-second.log
less /tmp/doq-second.log | grep early
```
Expected:
```
libngtcp2: I00000071 0xcb2e189dd4bb18e4435c80cfdfe29d30 con discarding early key
[1797272597] doqclient[11901:0] notice: early data was accepted by the server
```
14. (Optional) Cleanup
```
rm /tmp/doq-transport.bin /tmp/doq-session.bin
rm /tmp/doqclient
```
