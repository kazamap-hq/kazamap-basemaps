# kazamap-basemaps

Ready-made blank basemaps for [kazamap](https://kazamap.com): maps with only administrative boundaries and place names, to put your own data on.

The files are published as [releases](https://github.com/kazamap-hq/kazamap-basemaps/releases). The tag is the date the release was made. A release is never replaced once published.

## Files

Each basemap is two files, and kazamap needs both:

| File | Contents |
|---|---|
| `<id>.json` | Description: size and sha256 of the map, the data it was made from, attribution |
| `<id>-<tag>.pmtiles` | The map as vector tiles ([PMTiles](https://docs.protomaps.com/pmtiles/) v3) |

`SHA256SUMS` has the sha256 of all files of the release.

## Using a basemap in kazamap

kazamap downloads the version its region pack names, in the first setup or in System settings.

For a kazamap without internet access, download the two files on another machine and choose **Add from files** in System settings.

## Building a basemap yourself

kazamap can build the same basemaps from the source data (**Build it here** in System settings), and **Export** gives you the two files.

The releases here are made with the scripts in [`api/tools/basemap_release`](https://github.com/kazamap-hq/kazamap/tree/main/api/tools/basemap_release) of kazamap. They need docker and the region pack:

```sh
cd api
npx tsx tools/basemap_release/build.ts <id> --out build
npx tsx tools/basemap_release/release.ts --tag <YYYY-MM-DD> --out release build/<id>.json
```

## Terms

The basemaps are made by processing public data. Show the attribution in `<id>.json` where you use or redistribute a map. The notes of each release name the sources and what was done to them. The basemaps are not products of the agencies that publish the source data, and are not endorsed by them.
