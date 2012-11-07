##Introduction
**bintalk** is a lightweight tool which is used to encode/decode structured data to/from binary. **bintalk** use a source file which describes the structured data to generate encoding/decoding code of a specified language. Diverse languages can communicate to each other freely based on the same set of data descriptions by using the generated code.  
Unlike other systems(JSON, XML, ProtocolBuffers...), **bintalk** is a very small and lightweight tool. The encoded binary data contains no meta data and is small enough to be transmitted through network. For each supported language, there is a very efficient runtime library which simply encapsulate the binary operation of the language.   
**bintalk** is designed to support as many languages as possible. It's easy to integrate a new language into *bintalk**, as long as the language supports binary operations.  

* [[Getting Started]]
* [[Building]]
* [[Syntax]]
