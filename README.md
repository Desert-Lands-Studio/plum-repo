# plum-repo

The PlumOS package and update repository, served as plain files.

```
index                          <id> <version> <description> <sha256 of the .plpkg>   (one package per line)
packages/<id>.plpkg            tar: manifest.toml + main.plm; `ppm install <name>` downloads it
os/latest/                     the system update (`update-manifest.txt`, kernel, image, signed slot manifest);
                               not published at the moment, `ppm upgrade-os` reports no update until it is
```

On a PlumOS machine:

```
ppm set-repo https://raw.githubusercontent.com/Desert-Lands-Studio/plum-repo/main
ppm fetch-index
ppm install calc
ppm upgrade-os        # when an update is published: puts it in the inactive system slot; restart to try it
```

The hosting is not trusted: packages must match the sha256 in `index`, and the system is verified by its
signature at boot, whatever this repository contains. Regenerate the tree from a build with
`plumos/scripts/make-git-repo.sh <this dir> <raw base url> [image root] [version]`.
