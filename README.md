<p align="center">
  <img src=".github/assets/banner.svg" alt="easy-stun" width="100%">
</p>

<p align="center">
  <a href="https://github.com/interpretica-io/easy-stun/actions/workflows/release.yml"><img src="https://github.com/interpretica-io/easy-stun/actions/workflows/release.yml/badge.svg?branch=main" alt="Build"></a>
  <a href="https://github.com/interpretica-io/easy-stun/releases/latest"><img src="https://img.shields.io/github/v/release/interpretica-io/easy-stun?sort=semver&display_name=tag" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-linux%20%7C%20macos-informational" alt="Platforms">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/interpretica-io/easy-stun" alt="License"></a>
</p>

easy-stun is a STUN client for a CPE that sits behind NAT. It sends a STUN
Binding Request, reads the public address and port from the response, and
runs your script with that address. It sends keepalives so the NAT mapping
stays open, and it runs the script when an incoming UDP connection request
arrives (TR-069 Annex G / TR-111).

It is an IPv4 client only, not a STUN server.

## Install

Prebuilt binaries for Linux (x86_64, arm64) and macOS (arm64, x86_64) are on
the [releases page](https://github.com/interpretica-io/easy-stun/releases/latest).
OpenSSL is linked statically, so the binary does not need it at run time.

```sh
curl -LO https://github.com/interpretica-io/easy-stun/releases/latest/download/easy-stun-linux-x86_64.tar.gz
tar xzf easy-stun-linux-x86_64.tar.gz
./easy-stun --config easy-stun.conf
```

## Build from source

You need a C compiler, CMake 3.5 or later, Ninja (or Make) and the OpenSSL
headers.

- Debian/Ubuntu: `apt install build-essential cmake ninja-build libssl-dev`
- macOS: `brew install cmake ninja openssl@3`

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

On macOS, if CMake does not find OpenSSL, add
`-DOPENSSL_ROOT_DIR=$(brew --prefix openssl@3)`.

The build gives two targets:

- `easy-stun`, the command-line tool;
- `easy-stun-core`, a static library with the protocol code. To use it from
  another CMake project, add this repository with `add_subdirectory()` and
  link `easy-stun::core`. Set `-DEASY_STUN_BUILD_EXECUTABLE=OFF` to build
  only the library.

## Run

```sh
easy-stun --config <file> [--fork]
```

- `--config <file>`: the configuration file (required).
- `--fork`: detach and run in the background.

## Configuration

One `key value` pair per line, separated by a single space. All keys are
required except `interface`.

| Key                  | Value                                                                  |
| -------------------- | ---------------------------------------------------------------------- |
| `local-port`         | Local UDP port. `any` or `0` lets the OS pick one.                     |
| `remote-addr`        | STUN server host name or IPv4 address.                                 |
| `remote-port`        | STUN server port, usually `3478`.                                      |
| `username`           | User name for MESSAGE-INTEGRITY.                                       |
| `password`           | Password for MESSAGE-INTEGRITY.                                        |
| `script`             | Program to run on events, see [Script hooks](#script-hooks).           |
| `keepalive-interval` | Seconds between keepalives. `0` disables them.                         |
| `acs-addr`           | ACS host. Keepalives go to it as well as to the STUN server.           |
| `acs-port`           | ACS port.                                                              |
| `restart-interval`   | Seconds to wait before reconnecting after an error. `0`: exit instead. |
| `interface`          | Optional. Send all traffic through this network interface.             |

`interface` uses `SO_BINDTODEVICE` on Linux (needs root or `CAP_NET_RAW`)
and `IP_BOUND_IF` on macOS.

Example:

```
local-port any
remote-addr stun.example.com
remote-port 3478
username cpe-0001
password secret
script /usr/local/bin/easy-stun-hook
keepalive-interval 30
acs-addr acs.example.com
acs-port 7547
restart-interval 5
interface eth0
```

## Script hooks

easy-stun runs `script` through `/bin/sh` and does not wait for it to finish.
It logs the exit code when the script exits.

| Event                                    | Command line                          |
| ---------------------------------------- | ------------------------------------- |
| A Binding response arrives              | `<script> bind <public-ip> <port>`    |
| A non-STUN packet arrives on the socket | `<script> cr <public-ip> <port>`      |

easy-stun does not parse the connection request yet: any UDP packet without
the STUN magic cookie counts as one.

## License

[MIT](LICENSE)
