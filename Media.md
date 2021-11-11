
***
### Create a gif/movie from folder of images:
```python
#!/usr/bin/env python

import os
import glob

files = sorted(glob.glob("/path/to/files/img*.bmp"))

outdir = "./Order"

if not os.path.exists(outdir):
    os.makedirs(outdir)

for i, f in enumerate(files):
    os.symlink(f, os.path.join(outdir, "%03d.bmp" % (i + 1)))
```

This sorts the images. Then:  
`ffmpeg -r 5 -intra -qscale 1 -i %03d.bmp out4.mp4`

Without any further options, ffmpeg's image2 demuxer will look for a sequence starting with 0. It'll also check around this index, with a default range of 5 (that's why it'll complain about no index in the range 0–4). Per the documentation, you have to set the start number if you want to start at an arbitrary index, like 837.

`ffmpeg -start_number 837 -i '%3d_1.png' -c:v libx264 out.mp4`
