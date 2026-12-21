# swell-sample-index

The index [swell](https://github.com/KTibow/swell) uses to find which Splice samples a song's vocals contain.

It covers 136,986 samples from 4,596 packs, about 26 MB. For each sample it has a melody contour (its pitch over time), its name, tempo and key, and the ID and pack that link to its page on Splice. There's no audio in it, and it can't be turned back into audio. Not affiliated with Splice.

The index is on the [releases page](https://github.com/KTibow/swell-sample-index/releases) as one `.tar`. Swell downloads it the first time you press **Find samples** and checks its SHA-256. To put it there yourself:

```sh
mkdir -p ~/.local/share/swell/sample-index
tar -xf swell-sample-index.tar -C ~/.local/share/swell/sample-index
```

`manifest.json` lists the files with their sizes and checksums. The code that reads them is swell's [`src/lib/samples`](https://github.com/KTibow/swell/tree/main/src/lib/samples).
