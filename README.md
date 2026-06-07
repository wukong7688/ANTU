# ANTU

Copyright (c) 2014-2024, The ANTU Project  
Portions Copyright (c) 2012-2013 The Cryptonote developers.

---

## Table of Contents

- Development Resources
- Vulnerability Response
- Research
- Announcements
- Translations
- Coverage
- Introduction
- About This Project
- Supporting The Project
- License
- Contributing
- Scheduled Software Upgrades
- Compiling ANTU From Source
- Dependencies
- Internationalization
- Using Tor
- Pruning
- Debugging
- Known Issues

---

## Development Resources

- **Web:** [antu.org](https://antu.org)
- **Mail:** dev@antu.org
- **GitHub:** [https://github.com/ANTU-Project/ANTU](https://github.com/ANTU-Project/ANTU)
- **IRC:** #antu-dev on Libera

> It is HIGHLY recommended that you join the #antu-dev IRC channel if you are developing software that uses ANTU. Due to the nature of this open source software project, joining this channel and idling is the best way to stay updated on best practices and new developments in the ANTU ecosystem. If you do not, you risk wasting resources on developing integrations that are not compatible with the ANTU network.

---

## Vulnerability Response

Our Vulnerability Response Process encourages responsible disclosure. We are also available via HackerOne.

---

## Research

The ANTU Research Lab is an open forum where the community coordinates research into ANTU cryptography, protocols, fungibility, analysis, and more. We welcome collaboration and contributions from outside researchers!

The ANTU research community is available on IRC in #antu-research-lab on Libera, which is also accessible via Matrix.

---

## Announcements

You can subscribe to an announcement listserv to get critical announcements from the ANTU core team. The announcement list can be very helpful for knowing when software updates are needed.

---

## Translations

The CLI wallet is available in different languages. If you want to help translate it, see our self-hosted localization platform, Weblate, on translate.antu.org. Every translation must be uploaded on the platform; pull requests directly editing the code in this repository will be closed.

If you need help/support/info about translations, contact the localization workgroup. You can find the complete list of contacts on the repository of the workgroup: antu-translations.

---

## Coverage

See our coverage dashboard for the latest test coverage metrics.

---

## Introduction

ANTU is a private, secure, untraceable, decentralised digital currency. You are your bank, you control your funds, and nobody can trace your transfers unless you allow them to do so.

**Privacy:** ANTU uses a cryptographically sound system to allow you to send and receive funds without your transactions being easily revealed on the blockchain. This ensures that your purchases, receipts, and all transfers remain private by default.

**Security:** Using the power of a distributed peer-to-peer consensus network, every transaction on the network is cryptographically secured. Individual wallets have a 25-word mnemonic seed that is only displayed once and can be written down to backup the wallet. Wallet files should be encrypted with a strong passphrase to ensure they are useless if ever stolen.

**Untraceability:** By taking advantage of ring signatures, a special property of a certain type of cryptography, ANTU is able to ensure that transactions are not only untraceable but have an optional measure of ambiguity that ensures that transactions cannot easily be tied back to an individual user or computer.

**Decentralization:** The utility of ANTU depends on its decentralised peer-to-peer consensus network — anyone should be able to run the antu software, validate the integrity of the blockchain, and participate in all aspects of the antu network using consumer-grade commodity hardware.

---

## About This Project

This is the core implementation of ANTU. It is open source and completely free to use without restrictions, except for those specified in the license agreement below. There are no restrictions on anyone creating an alternative implementation of ANTU that uses the protocol and network in a compatible manner.

As with many development projects, the repository on GitHub is considered to be the "staging" area for the latest changes. Before changes are merged into that branch on the main repository, they are tested by individual developers in their own branches, submitted as a pull request, and then subsequently tested by contributors who focus on testing and code reviews.

**Anyone is welcome to contribute to ANTU's codebase!** If you have a fix or code change, feel free to submit it as a pull request directly to the "master" branch.

---

## Supporting The Project

ANTU is a 100% community-sponsored endeavor. If you want to join our efforts, the easiest thing you can do is support the project financially.

The ANTU donation address is:  
`888tNkZrPN6JsEgekjMnABU4TBzc2Dt29EPAvkRxbANsAnjyPbb3iQ1YBRk1UXcdRsiKc9dhwMVgN5S9cQUiyoogDavup3H`

Viewkey:  
`f359631075708155cc3d92a32b75a7d02a5dcf27756707b47a2b31b21c389501`

The Bitcoin donation address is:  
`1KTexdemPdxSBcG55heUuTjDRYqbC5ZL8H`

---

## License

See [LICENSE](LICENSE).

---

## Contributing

If you want to help out, see [CONTRIBUTING](CONTRIBUTING) for a set of guidelines.

---

## Scheduled Software/Network Upgrades

ANTU uses a scheduled software/network upgrade (hard fork) mechanism to implement new features into the ANTU software and network. This means that users of ANTU (end users and service providers) should run current versions and upgrade their software when new releases are available.

Dates are provided in the format YYYY-MM-DD. The "Minimum" is the software version that follows the new consensus rules. The "Recommended" version may include bug fixes and other new features that do not affect the consensus rules.

| Date | Version | Minimum | Recommended | Details |
|------|---------|---------|-------------|---------|
| XXXX-XX-XX | X.X.X.X | X.X.X.X | X.X.X.X | Details |

*X's indicate that these details have not been determined as of commit date.*  
*Indicates estimate as of commit date.*

### Release Staging Schedule and Protocol

Approximately three months prior to a scheduled software upgrade, a branch from master will be created with the new release version tag. Pull requests that address bugs should then be made to both master and the new release branch.

---

## Compiling ANTU From Source

### Dependencies

The following table summarizes the tools and libraries required to build.

| Dep | Min. Version | Vendored | Debian/Ubuntu Pkg | Arch Pkg | Optional | Purpose |
|-----|-------------|----------|-------------------|----------|----------|---------|
| GCC | 5 | NO | `build-essential` | `base-devel` | NO | C++17 compatible compiler |
| CMake | 3.16 | NO | `cmake` | `cmake` | NO | Build system |
| pkg-config | any | NO | `pkg-config` | `pkgconf` | NO | Dependency resolution |
| Boost | 1.70 | NO | `libboost-all-dev` | `boost` | NO | C++ libraries |
| OpenSSL | 1.1.1 | NO | `libssl-dev` | `openssl` | NO | Cryptography |
| ZMQ | 4.0 | NO | `libzmq3-dev` | `zeromq` | NO | Network messaging |
| libunbound | 1.8.0 | NO | `libunbound-dev` | `unbound` | NO | DNS resolution |
| libsodium | 1.0.16 | NO | `libsodium-dev` | `libsodium` | NO | Cryptography |
| libunwind | any | NO | `libunwind8-dev` | `libunwind` | YES | Stack traces |
| libreadline | 6.3 | NO | `libreadline6-dev` | `readline` | YES | Input handling |
| ldns | 1.6.17 | NO | `libldns-dev` | `ldns` | YES | SSL toolkit |
| expat | 1.1 | NO | `libexpat1-dev` | `expat` | YES | XML parsing |
| libpgm | 5.2.122 | NO | `libpgm-dev` | `libpgm` | NO | Reliable multicast |
| protobuf | 3.0.0 | NO | `libprotobuf-dev` | `protobuf` | YES | Protobuf serialization |
| hidapi | 0.8.0 | NO | `libhidapi-dev` | `hidapi` | YES | Hardware wallet |
| libusb | 1.0.12 | NO | `libusb-1.0-0-dev` | `libusb` | YES | USB hardware wallet |
| Qt | 5.9.7 | NO | `qttools5-dev-tools` | `qt5-tools` | YES | GUI wallet |

### Install All Dependencies at Once

**Debian/Ubuntu:**
```bash
sudo apt update && sudo apt install -y \
  build-essential cmake pkg-config libssl-dev libzmq3-dev \
  libunbound-dev libsodium-dev libunwind8-dev \
  liblzma-dev libreadline6-dev libldns-dev \
  libexpat1-dev libpgm-dev libhidapi-dev \
  libusb-1.0-0-dev libprotobuf-dev protobuf-compiler \
  git python3
```

**macOS:**
```bash
brew install cmake boost openssl zeromq libpgm \
  libsodium unbound hidapi expat libunwind-headers protobuf
```

### Build Instructions

```bash
# Clone the repository
git clone https://github.com/ANTU-Project/ANTU.git
cd ANTU

# Create build directory
mkdir build && cd build

# Configure
cmake ..

# Build with all CPU cores
make -j$(nproc)
```

**Build Options:**
```bash
# Release build (recommended for production)
make release-static -j$(nproc)

# Debug build
make debug -j$(nproc)

# Build specific targets
make daemon -j$(nproc)        # antud only
make simplewallet -j$(nproc)  # wallet CLI only
make rpc -j$(nproc)           # RPC server only
```

---

## Internationalization

See [translations](#translations).

---

## Using Tor

While ANTU isn't made to integrate with Tor, it can be used wrapped in torsocks, by setting the following configuration parameters and environment variables:

```bash
export DNS_PUBLIC=tcp
export TORSOCKS_ALLOW_INBOUND=1
torsocks ./antud --p2p-bind-ip 127.0.0.1 --no-igd
```

---

## Pruning

The blockchain can be pruned to save disk space by running:

```bash
./antud --prune-blockchain
```

---

## Debugging

This section is to be determined.

---

## Known Issues

### CMake 3.13+ Required

If you encounter errors with CMake 3.12 or earlier, upgrade to CMake 3.13+.

### Wallet Cache Issues

If the wallet cache becomes corrupted, delete the cache file and resync:
```bash
rm ~/.antu/wallet.cache
```

### Bootstrap Node Issues

If you have trouble connecting to the network, add a bootstrap node:
```bash
./antud --add-peer <ip:port>
```

---

*ANTU — Private, Secure, Untraceable.*
