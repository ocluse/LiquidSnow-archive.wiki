# Introduction

There are several extensions to various classes provided by Core. They are therefore divided into the general namespaces within which they fall This also makes it easy to use them without cluttering your code, as they only become available once you refer to a library that they target. Currently, there are:
1. Global Extensions- these are extensions that do not fall into any specific namespace.
2. Generic Extensions - These are extensions for the `System.Collections.Generic` namespace
3. ObjectModel Extensions - Are extensions for `System.Collections.ObjectModel` namespace
4. IO Extensions - are extensions targeting `System.IO` namespace.

## 1. Global Extensions
### `GetBytes<T>()`
Returns the bytes of a string for a particular encoding. Consider the example below:
```cs
string name = "Kay";
byte[] nameBytes=name.GetBytes<UTF8Encoding>();
```

As you can see, the return type is a byte array containing the sequence of bytes representing the string. The generic type T must be of type Encoding. Currently, supported encoding types are:
* UTF8Encoding
* UTF7Encoding
* ASCIIEncoding
* UTF32Encoding
* UnicodeEncoding.

### `GetString<T>()`
Returns the string represented by the provided bytes in a specific encoding. A usage scenario, like the one indicated below, is where you are reading from a file using a stream. As `stream.Read(byte[],int,int)` returns the result into a `byte[]`, using this function you can convert that result into it's representative string. For example:
```cs
using (FileStream fs = File.OpenRead("data.txt"))
{
  byte[] buffer=new byte[4];
  fs.Read(buffer, 0, buffer.Length);
  string characters = bufffer.GetString<ASCIIEncoding>();
}
```
See [`GetBytes<T>`](#`getbytes<t>`) for supported encodings

