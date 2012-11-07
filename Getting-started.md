##Quick Example
White a file named "example.btk" like this:
```
struct Address
{
    string city;
    string street;
}

struct User
{
    uint64 id;
    string name;
    Address[] addresses;
}
```
Then you can compile "example.btk" file with bintalk to generate code in C++:
```
bintalk -g cpp example.btk
```
"example.h" and "example.cpp" will be generated. Then you can use that code like this:
```cpp
#include "example.h"
#include <cstring>
class BinaryData : 
    public bintalk::BinaryReader,
    public bintalk::BinaryWriter
{
public:
    BinaryData(char* p):bin_(p), ptr_(0){}
    void reset() { ptr_ = 0; }
    virtual bool read(void* data, size_t len)
    {
        memcpy(bin_ + ptr_, data, len);
        ptr_ += len;
        return true;
    }
    virtual void write(const void* data, size_t len)
    {
        memcpy(data, bin_ + ptr_, len);
        ptr_ += len;
    }
private:
    char* bin_;
    int ptr_;
};

int main(int argc, char* argv[])
{
    User user1;
    user1.id = 999;
    user1.name = "user";
    Address addr;
    addr.city = "Beijing";
    addr.street = "Jie";
    user1.addresses.push_back(addr);

    char data[256];
    BinaryData bin(data);
    user1.serialize(&bin);
    bin.reset();

    User user2;
    user2.deserialize(&bin);
    // user2 now has the same data as user1.

    return 0;
}
```