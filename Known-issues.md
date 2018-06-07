
* **Filling up hard-drive (storage) space.**

As `gpseqc_estimate` makes a heavy usage of the `pybedtools` package, many temporary files are created and deleted during the analysis. If the execution crashes or is manually interrupted, some temporary files might not be automatically deleted. Use the `-T` option in `gpseqc_estimate` to set a manual temporary directory, and empty it manually.
