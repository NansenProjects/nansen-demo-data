# NANSEN demo data

Sample two-photon calcium imaging data for the [NANSEN](https://github.com/VervaekeLab/NANSEN) demo project ([Nansen_Demo](https://github.com/NansenProjects/Nansen_Demo)). The `downloadDemoData` session method in Nansen_Demo downloads these files into a session's raw data folder.

The files are attached to this repository's [releases](https://github.com/NansenProjects/nansen-demo-data/releases), not committed to it. A file's download URL has the form:

```
https://github.com/NansenProjects/nansen-demo-data/releases/download/<tag>/<file name>
```

## Contents of v1.0.0

| File | Size | Description |
| --- | --- | --- |
| `20220503_17_05_26_m1442-20220503-01_XYT_1000.raw` | 524,288,000 bytes | 1000 frames of 512 x 512 pixels, 16-bit, acquired with SciScan |
| `20220503_17_05_26_m1442-20220503-01_XYT_1000.ini` | 10,316 bytes | SciScan acquisition settings for the `.raw` file |

Recording: mouse m1442, 3 May 2022. The `.raw` file holds 1000 frames from that recording.

SHA-256 checksums:

```
8a5ea8d3a44a7addf482acaa88d742bac5a33ca4504918a6228c5710172ce5db  20220503_17_05_26_m1442-20220503-01_XYT_1000.raw
703bdb5126ea1baec749207ef78b42adc1c527595e6491152eefc3ef29bcbe38  20220503_17_05_26_m1442-20220503-01_XYT_1000.ini
```

## Versions

A release's files are never replaced. New or changed data gets a new tag, so URLs used by older versions of Nansen_Demo keep working.

## License

The data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.
