[![Build Status][ci-badge]][ci-link]
[![Docs status][docs-badge]][docs-link]
[![PyPI version][pypi-badge]][pypi-link]

# aiida-spice

AiiDA plugin for SPICE circuit simulation.

This plugin brings AiiDA's orchestration and provenance features to device-level electrical
simulation, with the aim of supporting a variety of FOSS and commercial simulator engines.

### Supported Simulators

- [ngspice](https://ngspice.sourceforge.io/)
- [Xyce](https://github.com/Xyce/Xyce)

## Installation

```
# Install this plugin
pip install aiida-spice

# Install a compatible spice engine
sudo apt install ngspice
```

[ci-badge]: https://github.com/infinitymdm/aiida-spice/workflows/ci/badge.svg?branch=main
[ci-link]: https://github.com/infinitymdm/aiida-spice/actions/workflows/ci.yml
[docs-badge]: https://readthedocs.org/projects/aiida-spice/badge
[docs-link]: http://aiida-spice.readthedocs.io/
[pypi-badge]: https://badge.fury.io/py/aiida-spice.svg
[pypi-link]: https://badge.fury.io/py/aiida-spice
