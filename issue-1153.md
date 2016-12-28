# Problem with RDI .pd0 file that was created with RDI software

**STATUS.** very much in-progress. Work is being done on the `dk` branch, which quite possibly won't even build. Since Dan is doing this over a break, he will not be pushing to this branch more than once a day or so.

**SUMMARY.** This page holds Dan's notes, as he works on these files for issue 1153 (https://github.com/dankelley/oce/issues/1153). The files are not public, and these notes may make no sense to anyone but Dan and Clark. I will write this as a diary, mainly.

## dataOffset differences

Below are cut/pasted from output with `debug`>3 or so.

**A**
```
  dataOffset= 28 88 154 692 962 1232 1248 1292 1308 1342 1350 
  sort(diff(dataOffset))= 8 16 16 34 44 60 66 270 270 538 
```

**B**
```
  dataOffset= 28 87 152 168 202 218 756 1026 1296 1566 1610 
  sort(diff(dataOffset))= 16 16 34 44 59 65 270 270 270 538 
```

**Observation** the first two are 1 element shorter for file B. I'm not sure why that would be, but perhaps things have changed in the format. The rest are more confusing. How can B have a data chunk that's 8 bytes long, when A has nothing that short? And what the heck is in such a chunk?  I'll need to read some more to learn. Maybe the codes will help

## codes

Codes are used in `R/adp.rdi.R` near line 92 to determine whether the file is of Sentinel V type. (Both files are.)

**A**
```
  codes[,1]= 7f 00 80 00 00 00 00 01 02 00 04 03 
  codes[,2]= 7f 00 00 01 02 03 70 70 70 32 70 70 
```

**B**
```
  codes[,1]= 7f 00 80 00 00 02 00 00 00 00 01 03 
  codes[,2]= 7f 00 00 70 32 70 01 03 02 04 70 70 
```

## A clue

I've been instrumenting the code (Clark -- none of this is being pushed to GH) and have seen that in the B file, the code "knows" that the file type is sentinelV at one spot, but then forgets that and thinks it's a workhorse. So we have a clue, finally.