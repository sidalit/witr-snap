<div align="center">

# witr

**Trace a running process to the service or shell that started it**

[![witr](https://snapcraft.io/witr/badge.svg)](https://snapcraft.io/witr)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [witr](https://github.com/pranshuparmar/witr), a command-line tool that traces a process back to the service or shell that started it.

</div>

---

## Getting Started

<a href="https://snapcraft.io/witr"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install witr
```

Connect the read-only process inspection interface before running witr.

```bash
sudo snap connect witr:system-observe
witr --pid 1 --tree
```

To allow reading the network socket tables used for port lookups:

```bash
sudo snap connect witr:network-observe
```

## Configure

There are no `snap set` options.

## Limitations

PID and process name lookups provide the broadest coverage. Environment variables, working directories and open descriptors may be hidden, especially for processes owned by another user. This limits file and port attribution. Docker and Kubernetes management sockets are outside the snap's scope.

## Build

```bash
git clone https://github.com/sidalit/witr-snap.git
cd witr-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/witr-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/pranshuparmar/witr/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/witr-snap/blob/main/LICENSE).
