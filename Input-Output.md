List of challenges and solutions relating to input/output

## Mount an external hard drive to WSL  
Create a mount location in WSL and mount the drive (assume the drive shows in Windows as “F:"):  
```
mkdir /mnt/f

mount -t drvfs f: /mnt/f
```  

One can then create and manipulate files from both Windows and WSL on the same external drive.
