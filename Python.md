
---
## Path sections in Python

The pathlib library provides several methods to extract different parts of a file path. Here are a few examples:

* **path.parent** returns the parent directory of the path.
* **path.name** returns the base name of the path (i.e., the file name without the directory).
* **path.stem** returns the file name without the extension.
* **path.suffix** returns the file extension (including the dot).
* **path.parts** returns a tuple of all the parts of the path, including the root, directories, and file name.

Example:
```python
from pathlib import Path
p = Path("/home/user/example.txt")
print(p.parent)  #  /home/user
print(p.name)  #  example.txt
print(p.stem)  #  example
print(p.suffix)  #  .txt
print(p.parts)  #  ('/', 'home', 'user', 'example.txt')
```
---
## Add src folder to PATH in a MAKEFILE
```makefile
PYTHONPATH=$(CURDIR)
export PYTHONPATH
```