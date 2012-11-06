##BTK File
A btk file is the source file of bintalk which can be used to describe structured data. A valid btk file can contain any number of definitions. If you want to use a definition, it must have been defined previously. If you want to use definitions in other btk file, you must "import" it.  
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

##Basic Data Types
bintalk use a set of basic data types to describe structured data. Each basic type can be translated to a type of a specific language.  

<table>
  <tr>
    <th>Type</th>
    <th>Desc</th>
    <th>C++ Type</th>
    <th>C# Type</th>
    <th>Python Type</th>
    <th>Erlang Type</th>
  </tr>
  <tr>
    <th>int64</th>
    <td>signed 64bit integer</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>


##Definitions
###Enumeration
###Struct
###Service