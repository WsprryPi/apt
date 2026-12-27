# WsprryPi APT distribution

This repository publishes signed Raspberry Pi OS package metadata. Follow [Install or update](https://pidocs.wsprrypi.net/devel/Install/index.html) for testing enrollment. If an earlier installation manages your RP1 driver or ownership is uncertain, stop before upgrading either package.

The Pages source is `main` → `/docs`. Keep `.nojekyll` and the generated `dists/` tree together. Retain prior by-hash indexes. Versioned Debian packages belong exclusively in immutable GitHub Releases, outside Git and Pages.

Prepare and verify snapshots with the WsprryPi maintainer tooling. Only copy the verified Pages output after independent verification of the release assets. Never add staging manifests, test repositories, signing materials, recovery files, or credentials here.
