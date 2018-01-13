To use  bulk loading. 
Go into the `ngraphstore.storage` folder and start the following:
```
./bulkload.sh 10 true /path/of/db "<http://your.default/graph>" file1 file2 file3 
```
This will create a DB at /path/of/db usin 10 cluster while ignoring errors. 
All triples will be put into the default graph. 

the single files will be first loaded in memory so either make sure the files can fit into memory or split them. 