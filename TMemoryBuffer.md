### Table of contents

  * [About](#about)
  * [Create](#create)
  * [Insert](#insert)
    * [AppendByte](#appendbyte)
    * [AppendData](#appenddata)
    * [GetAppendBuffer](#getappendbuffer)
    * [GetWriteBuffer](#getwritebuffer)
  * [Remove](#remove)
    * [Clear](#clear)
  * [Resize](#resize)
    * [SetBufferDataSize](#setbufferdatasize)
    * [SetBufferAllocSize](#setbufferallocsize)
  * [Values](#values)
      * [GetBufferData](#getbufferdata)
  * [Length](#length)
      * [GetBufferDataSize](#getbufferdatasize)
      * [GetBufferAllocSize](#getbufferallocsize)
  * [IsEmpty](#isempty)

### About

A TMemoryBuffer is a useful data structure for storing arbitrary sized blocks of memory. It is guarantees deletion of the memory block when the object is destroyed. This class based on wxWidgets wxMemoryBuffer api interface [https://docs.wxwidgets.org/trunk/classwx_memory_buffer.html](https://docs.wxwidgets.org/trunk/classwx_memory_buffer.html)

```pascal
uses
  container.memorybuffer;
 
type
  PMemoryBuffer = ^TMemoryBuffer;
  TMemoryBuffer = class
```



### Create

A new memory buffer can be created by call its constructor. It is also possible to reserve memory for items by the first argument.

```pascal
constructor Create (ASize : Int64 = 1024);
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create;
   
   FreeAndNil(buffer);
 end;
```



### Insert

There are several methods to append data to the buffer. 

#### AppendByte

Append a single byte to the buffer.

```pascal
procedure AppendByte (AData : Byte);
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create;
   buffer.AppendByte($0);
   buffer.AppendByte(255);
   
   FreeAndNil(buffer);
 end;
```

#### AppendData

Append a data block to the buffer.

```pascal
procedure AppendData (const AData; ASize : Int64);
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
   data : array [0 .. 10] of Integer;
  
 begin
   buffer := TMemoryBuffer.Create;
   buffer.AppendData(data, sizeof(Integer) * 10);
   
   FreeAndNil(buffer);
 end;
```

#### GetAppendBuffer

Ensure that the buffer is big enough and return a pointer to the start of the empty space in the buffer. This pointer can be used to directly write data into the buffer, this new data will be appended to the existing data.

```pascal
function GetAppendBuffer (ASizeNeeded : Int64) : Pointer;
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
   data : array [0 .. 10] of Integer;
  
 begin
   buffer := TMemoryBuffer.Create;
   Move(data, buffer.GetAppendBuffer(data, sizeof(Integer) * 10), sizeof(Integer) * 10);
   
   FreeAndNil(buffer);
 end;
```

#### GetWriteBuffer

Ensure the buffer is big enough and return a pointer to the buffer which can be used to directly write into the buffer up to sizeNeeded bytes.

```pascal
function GetWriteBuffer (ASizeNeeded : Int64) : Pointer;
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
   data : array [0 .. 10] of Integer;
  
 begin
   buffer := TMemoryBuffer.Create;
   Move(data, buffer.GetWriteBuffer(data, sizeof(Integer) * 10), sizeof(Integer) * 10);
   
   FreeAndNil(buffer);
 end;
```



### Remove

The methods to remove data from the buffer. 

#### Clear

Clear the buffer contents.

```pascal
procedure Clear;
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create;
   buffer.Clear;
   
   FreeAndNil(buffer);
 end;
```



### Resize

The methods to resize buffer.

#### SetBufferDataSize

Sets the length of the data stored in the buffer. Mainly useful for truncating existing data.

```pascal
procedure SetBufferDataSize (ASizeUsed : Int64);
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create(1024);
   buffer.SetBufferDataSize(128);
   
   FreeAndNil(buffer);
 end;
```

#### SetBufferAllocSize

Ensures the buffer has at least size bytes available.

```pascal
procedure SetBufferAllocSize (ASize : Int64);
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create;
   buffer.SetBufferAllocSize(1024);
   
   FreeAndNil(buffer);
 end;
```



### Values

To get value for a TMemoryBuffer use GteBufferData function.

#### GetBufferData

Return a pointer to the data in the buffer.

```pascal
function GetBufferData : Pointer;
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
   data : array [0 .. 10] of Integer;
  
 begin
   buffer := TMemoryBuffer.Create(1024);
   buffer.SetBufferDataSize(sizeof(Integer) * 10);
   Move(buffer.GetBufferData^, data, sizeof(Integer) * 10);
   
   FreeAndNil(buffer);
 end;
```



### Length

Get buffer size.

#### GetBufferDataSize

Returns the length of the valid data in the buffer.

```pascal
function GetBufferDataSize : Int64;
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create(1024);
   buffer.SetBufferDataSize(128);
   writeln(buffer.GetBufferDataSize);
   
   FreeAndNil(buffer);
 end;
```

#### GetBufferAllocSize

Returns the size of the buffer.

```pascal
function GetBufferAllocSize : Int64;
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create(1024);
   writeln(buffer.GetBufferAllocSize);
   
   FreeAndNil(buffer);
 end;
```



### IsEmpty

Returns true if the buffer contains no data.

```pascal
function IsEmpty : Boolean;
```

###### Example

```pascal
uses
  container.memorybuffer;
  
 var
   buffer : TMemoryBuffer;
  
 begin
   buffer := TMemoryBuffer.Create(1024);
   if buffer.IsEmpty then
     ;
   
   FreeAndNil(buffer);
 end;
```

