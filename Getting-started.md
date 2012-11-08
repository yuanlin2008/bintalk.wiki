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
#include "bintalk/MemoryReader.h"
#include "bintalk/MemoryWriter.h"

int main(int argc, char* argv[])
{
    User user1;
    user1.id = 999;
    user1.name = "user";
    Address addr;
    addr.city = "Beijing";
    addr.street = "Jie";
    user1.addresses.push_back(addr);

    bintalk::BINARY data;
    bintalk::MemoryWriter w(&data);
    user1.serialize(&w);

    User user2;
    bintalk::MemoryReader r(&data);
    user2.deserialize(&r);
    // user2 now has the same data as user1.

    return 0;
}
```

##Service Example
Write another btk file named "service.btk" like this:
```
#import example.btk
service UserService
{
    createUser(User user);
    deleteUser(uint64 id);
}
```
Then you can compile "service.btk" file with bintalk to generate code in C++:
```
bintalk -g cpp service.btk
```
"service.h" and "service.cpp" will be generated. Then you can use that code like this:
```cpp
#include "service.h"
...
class Stub : public UserServiceStub
{
public:
    Stub(bintalk::BinaryWriter* w):w_(w){}
    virtual bintalk::BinaryWriter* methodBegin() { return w_; }
    virtual void methodEnd() {}
    bintalk::BinaryWriter* w_;
};
class Proxy : public UserServiceProxy
{
public:
    virtual bool createUser(User& user) { return true; }
    virtual bool deleteUser(bintalk::UINT64 id) { return true; }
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

    bintalk::BINARY data;
    bintalk::MemoryWriter w(&data);

    Stub stub(&w);
    stub.createUser(user1);

    bintalk::MemoryReader r(&data);
    Proxy proxy;
    // Proxy::createUser is invoked here.
    UserServiceDispatcher::dispatch(&r, &proxy);
    return 0;
}
```