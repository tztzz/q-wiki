---
tags:
    - re
    - meta
---

Obtain all strings contained within an executable or search for certain strings:

```
$ strings target.exe
$ strings target.exe | grep <string>
```

Extract data/files that have been embedded inside an executable:

```
$ binwalk test.exe
```

Generate an entropy graph, representing the randomness of data contained within a file. Keep in mind that, compression and encryption algorithms seek to remove repetiitive data. Entropy analysis can be used to identify sections of a file that may be compressed/encrypted.[^1]

```
$ binwalk -E target.exe
$ binwalk -E target.exe --png 
```


[^1]: https://github.com/ReFirmLabs/binwalk/wiki/Generating-Entropy-Graphs
