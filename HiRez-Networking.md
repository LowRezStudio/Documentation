<!--
Title: HiRez Networking
Author: Xiloe (Tom)
Date: 07/22/2024
Last edit: 07/22/2024
Note: This is not finished and contains most of the useful information
 -->

# The Basics
## A typical HiRez game made with UDK
A typical HiRez game made with UDK would have two different servers :
- A login server
- A game server

The login server is a custom piece of code that manages the authentication state of each player, their accounts, inventories, characters, the chat messages, basically everything that is not going on in the game world.

The game server is usually just a version of the game compiled to have a server mode (like UT3 does) and they run those headlessly and connect the clients to them using the help of the login server, usually by running `open xxx.xxx.xxx.xxx:xxxx/MAP_NAME?params` in the background to tell your client to hop on that game server

## What is Marshalling?
According to WikiPedia : << *In computer science, marshalling or marshaling is the process of transforming the memory representation of an object into a data format suitable for storage or transmission, especially between different runtimes. It is typically used when data must be moved between different parts of a computer program or from one program to another. * >>

All that basically means that you transform a data structure, let's say an array of objects (like a JSON file) to binary, main advantages are that it's smaller in size, faster to process, and pretty easy to do.

## MCTSInterface.dll
In the game files (not all HiRez games*) you will probably see this `MCTSInterface.dll` file, which is basically a library helper they made to easily Marshal / Un-marshal data from the login server and do a bunch of other things like getting data, setting data...

\* Some HiRez games does not have this file present in the game folder as they use it as a static library (.LIB) and not a dynamic library (.DLL)

# Diving into MCTSInterface.dll
## What does the library actually do ?
As said earlier it is a library to help manage the TCP packets of the login server, it can do a lot of things, including but not limited to :
- Encryption of the packets
- Decryption of the packets
- Marshalling of the packets
- Un-Marshalling of the packets
- Classes to make packets easily
- Functions to read/write packets
- Functions to get data from a database and set data on the database

## The main classes
The main classes we are going to look at are called :
- `CPackage`
- `CMarshal`
- `CMarshalRowSet`
- `CMarshalRow`
- `CMarshalEntry`

and we have two fields called :
- `s_pFields`
- `s_pFunctions`

## CPackage
A `CPackage` is basically a "Package" it is mostly used to contain a Packet raw data and can also be saved to a file using a member function of the `CPackage` class, it can also be encrypted or decrypted if needed.

### Encryption
Most modern HiRez games use packet encryption, which boils down to using Crypto++'s Salsa20 implementation, the client will send the first unencrypted packet to the server containing a `KEY_BLOB` blob that contains the Key and IV to initialize the Salsa20 encryption/decryption classes on the server (MCTSInterface.dll is also used on the login server, it's a shared lib), from there all the packets are encrypted

## CMarshal
The `CMarshal` class is basically the root object of a JSON file, it usually contains a root `CMarshalRowSet`

## CMarshalRowSet
As the name implies, it is a set of rows, an array of array as you will, this just contains a bunch of arrays, every packet starts by a root rowset

## CMarshalRow
This is a row, or you could call it an array, it is usually in a `CMarshalRowSet` and contains `CMarshalEntry`ies

## CMarshalEntry
This is an entry, it contains the actual data you're looking for, let's say this is a ACCOUNT_ID entry, it would contain the ID

# Going deeper
## Fields and Functions
The fields and Functions are a bit confusing at first but it's easy when you understand it, basically there are two lists that are generated and put into the memory (you can't find them in the assembly as is), one for the "fields" and one for the "functions"

what is a field anyways? a field is what's used in the `CMarshalEntry`ies to know how to process the packet / make a packet, it basically tells you the name of the field, example: PLAYER_ID, it tells you the index of that field in the context of an array (imagine all the fields in a big array, this is the index it's at), as well as the type of the field, which can be Int, String, Float,..... as well as custom types like ID, Blob, DataSet, DateTime.... those are important to know the bytesize of each field.

functions on the other hands are more like packet names, a packet ALWAYS starts with the function ID (or function name hashed using FNV1-a on modern games like paladins/smite), it tells you what the packet does basically, example: GSC_USER_LOGIN is the login request from the client to the server while GSC_USER_LOGIN_RESPONSE is the response

## Parsing
Now that we know all that information, parsing is a bit easier, to be able to parse a packet we will need to dump the fields and functions list beforehand with a tool we made or by copying the memory using something like CheatEngine.

(All packets will be unencrypted for the sake of simplicity and ease of understanding)
Now let's take a look at a random packet, like the VOIP_CONFIG packet the raw data as a byte array would look something like that:
`0x35, 0x00, 0x84, 0x01, 0x03, 0x00, 0xB1, 0x02, 0x1F, 0x00, 0x68, 0x74, 0x74, 0x70, 0x73, 0x3A, 0x2F, 0x2F, 0x77, 0x77, 0x77, 0x2E, 0x67, 0x61, 0x70, 0x2E, 0x76, 0x69, 0x76, 0x6F, 0x78, 0x2E, 0x63, 0x6F, 0x6D, 0x2F, 0x61, 0x70, 0x69, 0x32, 0x2F, 0x2D, 0x05, 0x06, 0x00, 0x61, 0x61, 0x75, 0x73, 0x65, 0x72, 0xA8, 0x03, 0x00, 0x00`

The next two bytes `3500` is for the size of the packet data, not including those 2 bytes, this is little endian so it would translate to 0x0035 which would be 53 bytes of data

The next two bytes `8401` is the function id, in this case it would translate to VOIP_CONFIG

The next two bytes `0300` is what I call the EntryCount, it is the count of total `CMarshalEntry`ies in the packet, in this case, 3 entries total

Now that the packet "header" is out of the way we can finally start reading fields!
Fields are always read like that : Field ID (2bytes) -> Data (nBytes) and in some rare case like strings, Field ID (2bytes) -> Length (2bytes) -> Data (nBytes)

So here the first field would be `B102` which translate to HOST_NAME in the field list, the type is String. Since this is a String, the next two bytes is the length of that string, in this case `1F00`, then the next 31 bytes are the string, which translates to `https://www.gap.vivox.com/api2/`

Now we are reading a new field, and we got like that until the end.

Here is the fully parsed packet in a JSON format :
```json
{
  "function_name": "VOIP_CONFIG",
  "entry_count": 3,
  "entries": {
    "HOST_NAME": {
      "dataset": {},
      "type": "String",
      "value": "https://www.gap.vivox.com/api2/"
    },
    "PASSWORD": {
      "dataset": {},
      "type": "String",
      "value": ""
    },
    "USER_NAME": {
      "dataset": {},
      "type": "String",
      "value": "aauser"
    }
  }
}
```

## Parsing different field types
This is how you would parse *any* field type :

- String: ID(2bytes) - Length(2bytes) - Data(nBytes)
- Float: ID(2bytes) - Data(4bytes)
- Int: ID(2bytes) - Data(4bytes)
- Dword: ID(2bytes) - Data(4bytes)
- Word: ID(2bytes) - Data(2bytes)
- Byte: ID(2bytes) - Data(1byte)
- DataSet: ID(2bytes) - RowCount(2bytes) - (first row)  EntryCount(2bytes) - recursive Entry
- DateTime: ID(2bytes) - Data(8bytes)
- Qword: ID(2bytes) - Data(8bytes)
- Guid: ID(2bytes) - Data(16bytes)
- Blob: ID(2bytes) - Length(4bytes) - Data(nBytes)
- ID*: ID(2bytes) - Data(4bytes)

\* There are different type of IDs but I won't go into details here