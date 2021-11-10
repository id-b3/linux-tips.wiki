List of challenges and solutions to file manipulation problems.

### Copying specific files, keep folder structure.
[You can use find and cpio in pass through mode](https://unix.stackexchange.com/questions/83593/copy-specific-file-type-keeping-the-folder-structure)  
`find . -name '*.csv' | cpio -pdm  /target`  
This will find all .csv files in the current directory and below and copy them to /target maintaining the directory structure rooted in ..  
If you use `find /path/to/files -name '*.csv' | cpio -pdm /target` it will find all of the file in /path/to/files and below and copy them to /target/path/to/files and below.  
