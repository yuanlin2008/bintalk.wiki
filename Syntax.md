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


##Basic Data Types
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
</table>

The size of dynamic types(string, binary) can be limited by appending "(integer)".  
```
string(32)
```
This means that this string type can contain characters up to 32.
##Enumeration
Enumeration can be used to set up collections of named integer constants. It is similar to c++ "enum". The difference is that you can not set the value of an item manually and the number of the items in an enumeration can not exceeds 256.  
The definition of a enumeration type should be:  
```
enum EnumName
{
    enum_item0,
    enum_item1,
    ...
    enum_itemN,
}
```
##Data Field  
```
data_type field_name
```
"data_type" can be any of the basic data types, or the user defined data types(enum, struct).  
for example:
```
int32 f1
```
If you want to represent an array of a specific type, you can append "[]" to the end of the "data_type".  
for example:
```
int32[] f_array
```
You can also limit the size of the array by filling a integer value:  
```
int32[8] f_array
```
This means that f_array field can contain at most 8 int32 values.  

##Structure
Structure can be used to describe a user defined data type which consist of other data types. It is similar to c++ "struct".  
The definition of a structure type should be:  
```
struct StructName
{
    data_field1;
    ...
    data_fieldN;
}
```
A structure can be derived from other structure:  
```
struct StructName : ParentStructName
```
The derived structure will contain the data fields of it's parent structure.

##Service
Service represents a functional interface which will always be used to construct "RPC" systems. A service consists of methods with parameters. Strictly speaking, service is not a general "RPC" interface. Methods only have parameters, but no return value. It is just a data passing interface.
```
service ServiceName
{
    method_name1(field1, field2, ..., fieldN);
    ...
    method_nameN(...);
}
```
Service can also be derived:
```
service ServiceName : ParentServiceName
```
The derived service will contain the methods of it's parent service.