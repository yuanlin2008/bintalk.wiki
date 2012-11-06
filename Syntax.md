##BTK File
A btk file is the source file of bintalk which can be used to describe structured data. A valid btk file can contain any number of definitions. If you want to use a definition, it must have been defined previously. If you want to use definitions in other btk file, you must "import" the file.  
A skeleton of a btk file should be:  

```
#import OtherFile1.btk
...
#import OtherFileN.btk

definition1
definition2
...
definitionN
```
##Definitions
###Enumeration
###Struct
###Service