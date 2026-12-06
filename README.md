# KubeMine Data

The versioned datasets the platform seeds from: the global registries a
Minecraft client syncs at configuration, and later the blockstate and item
registries the cell simulations warm up from. The Registry service loads a
dataset into its store once; everything downstream reads the store.

## Layout

```
datasets/<domain>/<version>/
    manifest.json                      what the dataset is, and every file in it
    registries/minecraft/<name>.json   one registry per file, ordered
```

Each registry file holds its own id and its entries in the order that defines
their numeric ids on the client — the order is part of the data:

```json
{
 "id": "minecraft:worldgen/biome",
 "entries": [
  "minecraft:badlands",
  "minecraft:bamboo_jungle"
 ]
}
```

The manifest enumerates every file, because a plain file fetch cannot list a
directory:

```json
{
 "domain": "minecraft",
 "version": "26.3",
 "protocol": 777,
 "registries": [
  "registries/minecraft/banner_pattern.json"
 ]
}
```

## How the platform reads this

The Registry service fetches `datasets/<domain>/<version>/manifest.json` over
plain HTTPS — this repository is public, so no credentials are involved:

```
https://raw.githubusercontent.com/KubeMine/kubemine-data/refs/heads/main/datasets/minecraft/26.3/manifest.json
```

It then fetches exactly the files the manifest lists, and publishes the set
into its own store as one immutable version. Publishing the same version
again changes nothing; a new version appends. Nothing in the platform reads
this repository on the serving path — only at seeding, when a version is
missing from the store.

## Adding a dataset

Add a directory under `datasets/` with its manifest and registry files, and
open it as a pull request so the data diff is reviewed like code. When a new
Minecraft version ships, its dataset is a new directory here; the services
that pin a client version move to it by configuration, not by a release.
