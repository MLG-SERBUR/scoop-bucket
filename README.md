# scoop-bucket

Personal Scoop bucket.

```powershell
scoop bucket add mlg https://github.com/MLG-SERBUR/scoop-bucket
scoop install mlg/ffmpeg8
```

- `ffmpeg8`: BtbN FFmpeg 8.1 branch build (nv-codec-headers sdk/13.0,
  NVENC driver floor 570), aliased shim (`ffmpeg8` only;
  ffplay/ffprobe deleted on install) so it coexists with the main bucket `ffmpeg`.
