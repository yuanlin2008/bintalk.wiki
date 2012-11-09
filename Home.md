**bintalk** is a lightweight tool which is used to encode/decode structured data to/from binary.  
##Purpose
The initial motivation to design **bintalk** is to facilitate online game development. An online game may have a variety of backend servers implemented by different languages. These servers need to communicate with each other in an efficient way. Maybe, the client also has the requirement to be implemented on diverse platforms using different language, and they also need to communicate with the server using binary network protocol. **bintalk** is for the scenario.  

##Introduction
**bintalk** use a source file which describes the structured data to generate encoding/decoding code of a specified language. Diverse languages can communicate to each other freely based on the same set of data descriptions by using the generated code.  
Unlike other systems(JSON, XML, ProtocolBuffers...), **bintalk** is a very small and lightweight tool. The encoded binary data contains no meta data and is small enough to be transmitted through network. For each supported language, there is a very efficient runtime library which simply encapsulate the binary operation of the language.   
**bintalk** is designed to support as many languages as possible. It's easy to integrate a new language into *bintalk**, as long as the language supports binary operations.  

* [[Getting Started]]
* [[Building]]
* [[Syntax]]
* [[Cpp Guide]]
* [[C# Guide]]
* [[Python Guide]]
* [[Erlang Guide]]