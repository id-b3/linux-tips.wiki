List of challenges and solutions to file manipulation problems.

***

### Copying specific files, keep folder structure.
[You can use find and cpio in pass through mode](https://unix.stackexchange.com/questions/83593/copy-specific-file-type-keeping-the-folder-structure)  
`find . -name '*.csv' | cpio -pdm  /target`  
This will find all .csv files in the current directory and below and copy them to /target maintaining the directory structure rooted in ..  
If you use `find /path/to/files -name '*.csv' | cpio -pdm /target` it will find all of the file in /path/to/files and below and copy them to /target/path/to/files and below.  

***
### Move all files one directory up.  
[Use the find tool with "execdir" and mv.](https://stackoverflow.com/questions/19880246/move-only-files-recursively-from-multiple-directories-into-one-directory-with-mv)  
`find . -wholename '*/bronchial_parameters/*' -execdir mv {} .. \;`


***
### Copy all files with extension to another folder.  
[Use the find tool with "exec" and cp.](https://stackoverflow.com/a/15617049)  
`find . -name '*.csv' -exec cp {} /path/to/new/dir \;`

***
### Multithread find operation
[Use xargs](https://unix.stackexchange.com/questions/538631/multi-threaded-find-exec)  
`find . -type f -print0|xargs -0 -P 16 -I % admesh % -b %`

***
### Extract single file from tar into a given directory
[Use tar with wildcards](https://www.cyberciti.biz/faq/linux-unix-extracting-specific-files/)
`tar -zxvf [tar_file] --directory [destination] --wildcards "[file_to_extract]"`