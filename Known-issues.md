
* **Incompatibility with Python `<3.6.5`.**

`gpseqc` has been developed and tested in a Python 3.6.5 environment. Users have reported a 'sorting' error caused by `pybedtools` in Python 3.5.2 environments. We have not been able to reproduce this in Python 3.6.5.

* **Filling up hard-drive (storage) space.**

As `gpseqc_estimate` makes a heavy usage of the `pybedtools` package, many temporary files are created and deleted during the analysis. If the execution crashes or is manually interrupted, some temporary files might not be automatically deleted. Use the `-T` option in `gpseqc_estimate` to set a manual temporary directory, and empty it manually.
