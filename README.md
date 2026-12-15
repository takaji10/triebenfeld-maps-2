# Maps for the Trąbczyn and Zagórów edition (second set)

The second repository of image tiles for the edition at
https://takaji10.github.io/triebenfeld-letters/. The first,
https://github.com/takaji10/triebenfeld-maps, holds about 1 GB, the most GitHub
Pages takes, so maps added from 2026-12-15 are kept here. Each map is a folder
of IIIF level-0 static tiles with its `info.json` and a georeference annotation
(`georef.json`); `warp.html?map=<key>` lays a map over OpenStreetMap.

The register says which repository holds a map (`tiles_repo:` in the edition's
`reference/maps.yml`). It is made by the edition's scripts (`pipeline/maps/`),
not by hand: `docs/ADDING_A_MAP.md` in the edition's repository.
