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

A definition should be:
* Enumeration definition
* Structure definition
* Service definition


##Data Types
###Basic Data Types
**bintalk** use a set of basic data types to describe structured data. Each basic type can be translated to a type of a specific language.  

<table>
   <tr>
      <th>Type</th>
      <th>Desc</th>
   </tr>
   <tr>
      <td>double</td>
      <td>64 bits double precision floating point number </td>
   </tr>
   <tr>
      <td>float</td>
      <td>32 bits floating point number</td>
   </tr>
   <tr>
      <td>int64</td>
      <td>64 bits integer</td>
   </tr>
   <tr>
      <td>uint64</td>
      <td>64 bits unsigned integer</td>
   </tr>
   <tr>
      <td>int32</td>
      <td>32 bits integer</td>
   </tr>
   <tr>
      <td>uint32</td>
      <td>32 bits unsinged integer</td>
   </tr>
   <tr>
      <td>int16</td>
      <td>16 bits integer</td>
   </tr>
   <tr>
      <td>uint16</td>
      <td>16 bits unsigned integer</td>
   </tr>
   <tr>
      <td>int8</td>
      <td>8 bits integer</td>
   </tr>
   <tr>
      <td>uint8</td>
      <td>8 bits unsigned integer</td>
   </tr>
   <tr>
      <td>bool</td>
      <td>Boolean value(true or false)</td>
   </tr>
   <tr>
      <td>string</td>
      <td>8 bits character array</td>
   </tr>
   <tr>
      <td>binary</td>
      <td>uint8 array</td>
   </tr>
   <tr>
      <td></td>
   </tr>
</table>

###Use Defined Data Types
####Enumeration
####Structure

##Definitions
###Enumeration
###Struct
###Service