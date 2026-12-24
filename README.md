# plum-repo

The PlumOS package and update repository, served as plain files.

```
index                          <id> <version> <description> [url=<address>] <sha256>   (one package per line; signed)
keys                           the repository keys and revoked keys, signed by the off-line root key
packages/<id>.plpkg            a tar with the package; `ppm install <name>` downloads it
release packages-N             large packages (zstd), attached to a GitHub release and named by `url=`
os/latest/                     the system update (`update-manifest.txt`, kernel, image, signed slot manifest);
                               not published at the moment, `ppm upgrade-os` reports no update until it is
```

On a PlumOS machine this repository is the default: the address is one file of the system, `/System/Config/ppm/repo`
(in the style of FreeBSD's `FreeBSD.conf`; it can list mirrors). To use another repository, write it to
`/Data/Config/ppm/repo` with `ppm set-repo <url>`.

```
ppm fetch-index
ppm install calc
ppm install clang     # also: llc, opt, git, cargo
ppm install clangd    # C and C++ language server for Spectra (brings clang)
ppm upgrade-os        # when an update is published: puts it in the inactive system slot; restart to try it
```

The hosting is not trusted: `index` and `keys` are signed, packages must match the sha256 in `index`, and the system is verified by its
signature at boot, whatever this repository contains. Regenerate the tree from a build with
`plumos/scripts/make-git-repo.sh <this dir> <raw base url> [image root] [version]`.
