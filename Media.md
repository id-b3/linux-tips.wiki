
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