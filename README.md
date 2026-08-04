LeafChain Core
==============

https://leafole.dev

LeafChain Core is the reference implementation of the LeafChain network.

For an immediately usable binary version of LeafChain Core, see:
https://leafole.dev/downloads

What is LeafChain Core?
-----------------------

LeafChain Core connects to the LeafChain peer-to-peer network to download and
fully validate blocks and transactions.

It includes a wallet, command-line tools, and optional graphical user interface
support.

LeafChain is a decentralized cryptocurrency network based on LeafChain Core
technology, redesigned with its own parameters, identity, and network rules.

Further information about LeafChain Core is available in the [doc folder](/doc).

License
-------

LeafChain Core is released under the terms of the MIT license.

This project is based on LeafChain Core, originally released by the LeafChain Core
developers under the MIT license.

See [COPYING](COPYING) for more information.

Development Process
-------------------

The `master` branch contains the latest development version of LeafChain Core.

Changes are reviewed, tested, and merged carefully due to the security-critical
nature of cryptocurrency software.

The contribution workflow is described in [CONTRIBUTING.md](CONTRIBUTING.md).

Testing
-------

Testing and code review are essential parts of LeafChain Core development.

Because blockchain software handles financial assets, every change must be
properly reviewed and tested before being deployed.

### Automated Testing

Developers are encouraged to write unit tests for new features and improvements.

Unit tests can be compiled and executed using: ctest


Functional and integration tests are available in the `/test` directory.

### Manual Quality Assurance (QA) Testing

Large or security-sensitive changes should be tested by multiple developers
before being merged.

A test plan should be included for complex changes.

Translations
------------

Translations help make LeafChain accessible worldwide.

Community contributors can help translate the project and improve localization.

---

LeafChain Core
Copyright © LeafChain Developers

Based on LeafChain Core
