### Succeded to build deb package using:
`gbp buildpackage --git-export-dir=<debian_packaging_dir> --git-upstream-tree=debian/master`

### Release-like version debian/changelog created via
gbp dch --upstream-tag="v%(version)s"
