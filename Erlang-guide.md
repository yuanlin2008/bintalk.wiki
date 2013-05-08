## Generated Files
For a specified "Name.btk" file, a "Name.hrl" file which contains "enum" definations and "struct" record will be generated. For each "struct" defination, a module named "struct name.erl" will be generated which contains two exported functions to "serialize" and "deserialize" the record tuple of the "struct". For each "service" defination, two module named "service name_stub.erl" and "service name_proxy.erl" will be generated.

## Types
<table>
   <tr>
      <th>bintalk</th>
      <th>erlang</th>
   </tr>
   <tr>
      <td>double</td>
      <td>number</td>
   </tr>
   <tr>
      <td>float</td>
      <td>number</td>
   </tr>
   <tr>
      <td>int64</td>
      <td>number</td>
   </tr>
   <tr>
      <td>uint64</td>
      <td>number</td>
   </tr>
   <tr>
      <td>int32</td>
      <td>number</td>
   </tr>
   <tr>
      <td>uint32</td>
      <td>number</td>
   </tr>
   <tr>
      <td>int16</td>
      <td>number</td>
   </tr>
   <tr>
      <td>uint16</td>
      <td>number</td>
   </tr>
   <tr>
      <td>int8</td>
      <td>number</td>
   </tr>
   <tr>
      <td>uint8</td>
      <td>number</td>
   </tr>
   <tr>
      <td>bool</td>
      <td>atom 'ture' or 'false'</td>
   </tr>
   <tr>
      <td>string</td>
      <td>list</td>
   </tr>
   <tr>
      <td>binary</td>
      <td>binary</td>
   </tr>
   <tr>
      <td>enum</td>
      <td>macro defination</td>
   </tr>
   <tr>
      <td>struct</td>
      <td>tuple with record defination</td>
   </tr>
   <tr>
      <td>T[]</td>
      <td>list</td>
   </tr>
</table>