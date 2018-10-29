##### String

```
string ::= x52 b1 b0 <utf8-data> string #如果是x52 ('R')代表不是最后一块，如果是x53 ('S')表示最后一块；这个ｃｈｕｎｋ的长度就是0xb1b0代表的长度，后面的string仍然是x52 b1 b0 <utf8-data>这样的格式，因为有的时候字符串可能会很长，这种情况就需要拆分成多个ｃｈｕｎｋ．
       ::= S b1 b0 <utf8-data> #x53 ('S')表示字符串的最后一个ｃｈｕｎｋ．
       ::= [x00-x1f] <utf8-data> #长度小于32的字符串使用单字节编码，长度是[x00-x1f]-x00．
       ::= [x30-x33] b0 <utf8-data> #字符串的长度等于([x30-x33]-0x30)*256+xb0，这种长度下的字符串采用这种形式的编码(from Hessian2Input.java)．
```

A 16-bit unicode character string encoded in UTF-8. Strings are encoded in chunks. x53 ('S') represents the final chunk and x52 ('R') represents any non-final chunk. Each chunk has a 16-bit unsigned integer length value.

The length is the number of 16-bit characters, which may be different than the number of bytes.

String chunks may not split surrogate pairs.

_(字符串按块编码成UTF8格式，注意不是按字节编码，所以这里字符串的长度不是指的是编码后字节的个数．x53 ('S')表示是字符串的最后一块，因为有时候一个字符串的长度(按块编码)可能超出两个字节表示的长度，x52 ('R')表示非最后一块，每个块的长度都是一个１６ｂｉｔ的无符号整数．)_

_(也要注意字符串块可能不是成对的拆分)_

##### Integer

```
int ::= 'I' b3 b2 b1 b0
    ::= [x80-xbf]
    ::= [xc0-xcf] b0
    ::= [xd0-xd7] b1 b0
```

A 32-bit signed integer. An integer is represented by the octet x49 ('I') followed by the 4 octets of the integer in big-endian order.

value = (b3 << 24) + (b2 << 16) + (b1 << 8) + b0;

_(一个３２字节的符号整数，＇Ｉ＇开头，后面跟四个字节，按照ＢＩＧ－ＥＮＤＩＡＮ的顺序，计算方法如上．)_

Integers between -16 and 47 can be encoded by a single octet in the range x80 to xbf，value = code - 0x90

_(－１６到４７之间可以编码成单字节，计算方法如上．)_

Integers between -2048 and 2047 can be encoded in two octets with the leading byte in the range xc0 to xcf，value = ((code - 0xc8) << 8) + b0;

_(－２０４８到２０４７之间可以编码成双字节的，计算方法如上．)_

Integers between -262144 and 262143 can be encoded in three bytes with the leading byte in the range xd0 to xd7，value = ((code - 0xd4) << 16) + (b1 << 8) + b0;

_(－２６２１４４到２６２１４３之间可以编码成３字节的，计算方式如上．)_

##### Binary

```
binary ::= b b1 b0 <binary-data> binary
       ::= B b1 b0 <binary-data>
       ::= [x20-x2f] <binary-data>
```

Binary data is encoded in chunks. The octet x42 ('B') encodes the final chunk and x62 ('b') represents any non-final chunk. Each chunk has a 16-bit length value.

len = 256 * b1 + b0

_(二进制数据x42 ('B')开头的标识最后一块，x62 ('b')标识非最后一块，每个ｃｈｕｎｋ的长度为１６ｂｉｔ，计算方式如上．)_

Binary data with length less than 15 may be encoded by a single octet length [x20-x2f].

len = code - 0x20

_(长度小于１５的二进制数据的长度被编码成单个字节，计算方式如上．)_

##### Class-def和Object

```
class-def  ::= 'C' string int string*

object     ::= 'O' int value*
           ::= [x60-x6f] value*
```

对类定义，'C'是起始字符，string是类型，比如example.Car，int是域的数量，string*是每个域的定义．

对对象，有两种方式：
- 以'O'起始，int是对类定义的序号引用，value是域的值．
- [x60-x6f]是对类定义的序号引用(具体计算的时候要减去x60)，value是域的值．

```
class Car {
  String color;
  String model;
}

out.writeObject(new Car("red", "corvette"));
out.writeObject(new Car("green", "civic"));

---

C                        # object definition (#0)
  x0b example.Car        # type is example.Car
  x92                    # two fields
  x05 color              # color field name
  x05 model              # model field name

O                        # object def (long form)
  x90                    # object definition #0
  x03 red                # color field value
  x08 corvette           # model field value

x60                      # object def #0 (short form)
  x05 green              # color field value
  x05 civic              # model field value
```

##### Ref

```
ref ::= x51 int 
```

An integer referring to a previous list, map, or object instance. As each list, map or object is read from the input stream, it is assigned the integer position in the stream, i.e. the first list or map is '0', the next is '1', etc. A later ref can then use the previous object. Writers MAY generate refs. Parsers MUST be able to recognize them.

ref can refer to incompletely-read items. For example, a circular linked-list will refer to the first link before the entire list has been read.

A possible implementation would add each map, list, and object to an array as it is read. The ref will return the corresponding value from the array. To support circular structures, the implementation would store the map, list or object immediately, before filling in the contents.

Each map or list is stored into an array as it is parsed. ref selects one of the stored objects. The first object is numbered '0'.

_(引用一般发生在ｌｉｓｔ，ｍａｐ，或者对象实例中，每个ｌｉｓｔ，ｍａｐ或者对象从输入流读取时，会被分配一个整数的位置，第一个是０，下一个是１，以此类推，后面可以引用前面的对象．)_

_(并且可以引用未完成的读项，支持循环引用，看下面的例子)_

```
list = new LinkedList();
list.data = 1;
list.tail = list;

---
C
  x0a LinkedList
  x92 #LinkedList有两个域
  x04 head #一个是head
  x04 tail #一个是tail

o x90      # object stores ref #0，引用第０个对象，在这里就是上面的LinkedList定义．
  x91      # data = 1，第一个域即ｄａｔａ＝１
  x51 x90  # next field refers to itself, i.e. ref #0，下一个域引用的是自己，即循环引用，x51表示ｒｅｆ，x90是对象的序号即第０个对象．

注意这里仅仅是一个例子，解释协议定义中的含义，不是一个完整的上下文．
```


##### Type

```
type ::= string
     ::= int
```

A map or list includes a type attribute indicating the type name of the map or list for object-oriented languages.

Each type is added to the type map for future reference.

_(ｍａｐ或者ｌｉｓｔ包含类型属性，表示元素是什么样的类型，类型可以是字符串，也可以是定义过类型的ref引用．)_


_**上面只是列出了一些相对难于理解的协议部分进行解释，其他部分直接参照官方的Specification，理解协议的时候，如果字面上感觉比较晦涩，直接去阅读Hessian２实现的源代码，比如Hessian2Input，很多时候就会恍然大悟．**_



