Welcome to **FsStress.py**

***What's this ?***

FsStress is intended to measure file systems' performance in writing en reading. It reports the actions in .csv file.

***Documentation***

`python FsStress.py <command> <params> <dir>`

* command : [help|write|discover|read|rread]

* params : depth x nbDirs x nbFiles x sizeOfFiles

* dir : the directory to stress. Defaults to the current working directory.

***Examples***
* `python FsStress.py write 2x10` : writes 2 files of 10 MB each in the current dir.
* `python FsStress.py write mydir 4x20` : writes 4 files of 20 MB each in mydir.
* `python FsStress.py write mydir 3x5x10x100`: creates 3^5 dirs and writes 10 x 100 MB large files in each.
* `python FsStress.py discover` : scans the subdirs and files in current dir.
* `python FsStress.py read mydir`: scans mydir and reads every file.
* `python FsStress.py read 60 mydir` : scans mydir and **randomly** reads 1 kB file chunks during 60 seconds.

