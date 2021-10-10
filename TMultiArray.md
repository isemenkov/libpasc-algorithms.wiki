### Table of contents

  * [About](#about)
  * [TMultiValue](#tmultivalue)
  * [TOptionalMultiValue](#toptionalmultivalue)
  * [Create](#create)
  * [Insert](#insert)
    * [Append](#append)
    * [Prepend](#prepend) 
    * [Insert](#insert)
  * [Remove](#remove)
    * [Remove](#remove-1)
    * [Remove range](#remove-range)
    * [Clear](#clear)
  * [Value](#value)
  * [Length](#length)
  * [IsEmpty](#isempty)
  * [Iterate](#iterate)
    * [For ... in ...](#for--in-)
    * [FirstEntry](#firstentry)
    * [LastEntry](#lastentry)  
    * [TIterator](#titerator) 
      * [TOptionalIndex](#toptionalindex) 
      * [HasValue](#hasvalue)
      * [Prev](#prev)
      * [Next](#next)
      * [Value](#value)
      * [Index](#index)

### About

TMultiArray is a generic array of array of T which automatically increase in size. It is based on pascal's dynamic array structures.
TMultiArray internally stores all data in a safe manner for strings and user-defined data structures.

```pascal
uses
  container.multiarray, utils.functor;

type
  generic TMultiArray<T, BinaryCompareFunctor> = class
```

BinaryCompareFunctor is based on [utils.functor.TBinaryFunctor](https://github.com/isemenkov/pascalutils/blob/master/source/utils.functor.pas) interface and used to compare two array items in sort and search functions.



### TMultiValue

MultiValue uses as internal array item value.

```pascal
type
  TMultiValue = {$IFDEF FPC}specialize{$ENDIF} TArrayList<T, BinaryCompareFunctor>;
```



### TOptionalMultiValue

If macro `{$USE_OPTIONAL}` is defined, then all methods return a [TOptionalMultiValue](https://github.com/isemenkov/pascalutils/blob/master/source/utils.optional.pas) wrapper, otherwise TMultiValue.

```pascal
uses
  utils.optional;

type
  TOptionalMultiValue = {$IFDEF FPC}specialize{$ENDIF} TOptional<TMultiValue>;
```

For non-existent values, returns a empty TOptionalMultiValue if defined or an EIndexOutOfRangeException is thrown.

```pascal
type
  {$IFNDEF USE_OPTIONAL}
  EIndexOutOfRangeException = class(Exception);
  {$ENDIF}
```



### Create

A new multi array can be created by call its constructor. It is also possible to reserve memory for items by the first argument.

```pascal
constructor Create (ALength : Cardinal = 0);
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;

type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;

var
  arr : TIntegerMultiArray;

begin
  arr := TIntegerMultiArray.Create;

  FreeAndNil(arr);
end;
```



### Insert

There are several methods to insert array to the multi array. 

#### Append

Append an array to the end of a TMultiArray. Return true if the request was successful, false if it was not possible to add the new entry.

```pascal
function Append (ALength : Cardinal = 0) : Boolean;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  IntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  
  arr.Append;
  
  FreeAndNil(arr);
end;
```



#### Prepend

Prepend an array to the beginning of a TMultiArray.  Return true if the request was successful, false if it was not possible to add the new entry.

```pascal
function Prepend (ALength : Cardinal = 0) : Boolean;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  
  arr.Prepend;
  
  FreeAndNil(arr);
end;
```



#### Insert

Insert an array at the specified index in a TMultiArray. The index where the new value can be inserted is limited by the size of  the array. Returns true if successful, else false (due to an invalid index or if it was impossible to add the more entry).

```pascal
function Insert (AIndex : LongInt; ALength : Cardinal = 0) : Boolean;
```

###### Examples

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  
  arr.Insert(0);
  
  FreeAndNil(arr);
end;
```



### Remove

The methods to remove array from the multi array. 

#### Remove

Remove the array at the specified location in a TMultiArray. If the array at index doesn't exists, nothing happens and returns false.

```pascal
function Remove (AIndex: Cardinal) : Boolean;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  
  arr.Remove(0);
  
  FreeAndNil(arr);
end;
```



#### Remove range

Remove a range of arrays at the specified location in a TMultiArray. If the arrays at indexes don't exists, nothing happens and returns false.

```pascal
function RemoveRange (AIndex : LongInt; ALength : LongInt) : Boolean;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  
  arr.RemoveRange(0, 5);
  
  FreeAndNil(arr);
end;
```



#### Clear

Remove all arrays from a TMultiArray.

```pascal
procedure Clear;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  
  arr.Clear;
  
  FreeAndNil(arr);
end;
```



### Value

To get value from a TMultiArray use Value property.

```pascal
property Value [AIndex : LongInt] : {$IFNDEF USE_OPTIONAL}TMultiValue{$ELSE}TOptionalMultiValue{$ENDIF};
```

If index not exists returns empty [TOptionalMultiValue](#toptionalmultivalue) or raise EIndexOutOfRangeException.

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  
  writeln(arr.Value[0].Value[0]);
  
  FreeAndNil(arr);
end;
```



### Length

Get TMultiArray size.

```pascal
property Length : LongInt;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  writeln(arr.Length);
  
  FreeAndNil(arr);
end;
```



### IsEmpty

Return true if container is empty.

```pascal
function IsEmpty : Boolean;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  
begin
  arr := TIntegerMultiArray.Create;
  if arr.IsEmpty then
    ;
  
  FreeAndNil(arr);
end;
```



### Iterate

It is possible to iterate for TMultiArray arrays using `in` operator. Each value would present as [TMultiArrayList.TIterator](https://github.com/isemenkov/libpasc-algorithms/blob/master/source/container.multiarray.pas) object.

```pascal
uses
  container.multiarray, utils.functor;
  
type
  generic TMultiArray<T, BinaryCompareFunctor> = class
  type
    TIterator = class({$IFDEF FPC}specialize{$ENDIF} TBidirectionalIterator<T, TMultiValue>)
  end;
```

[TBidirectionalIterator](https://github.com/isemenkov/pascalutils/blob/master/source/utils.enumerate.pas) is a abstract class which provide interface for iterable object that can moves to both sides.



#### For ... in ...

Use for ... in ... operator for iterates over container arrays.

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  val : Integer;
  
begin
  arr := TIntegerMultiArray.Create;
  
  for val in arr do
    ;
  
  FreeAndNil(arr);
end;
```



#### FirstEntry

Retrive the iterator for first arrays in a multi array.

```pascal
function FirstEntry : TIterator;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  iterator : TIntegerMultiArray.TIterator;
  
begin
  arr := TIntegerMultiArray.Create;
  
  iterator := arr.FirstEntry;
  
  FreeAndNil(arr);
end;
```



#### LastEntry

Retrive the iterator for last array in a multi array.

```pascal
function LastEntry : TIterator;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  iterator : TIntegerMultiArray.TIterator;
  
begin
  arr := TIntegerMultiArray.Create;
  
  iterator := arr.LastEntry;
  
  FreeAndNil(arr);
end;
```



#### TIterator

##### TOptionalIndex

If macro `{$USE_OPTIONAL}` is defined, then [Index](#index) method return a [TOptionalIndex](https://github.com/isemenkov/pascalutils/blob/master/source/utils.optional.pas) wrapper, otherwise `LongInt`. 

```pascal
uses
  utils.optional;

type
  TOptionalIndex = {$IFDEF FPC}specialize{$ENDIF} TOptional<LongInt>;
```

For non-existent index, returns a empty TOptionalIndex if defined or an EIndexOutOfRangeException is thrown.

```pascal
type
  {$IFNDEF USE_OPTIONAL}
  EIndexOutOfRangeException = class(Exception);
  {$ENDIF}
```



##### HasValue

Return true if iterator has correct value.

```pascal
function HasValue : Boolean;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  iterator : TIntegerMultiArray.TIterator;
  
begin
  arr := TIntegerMultiArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```



##### Prev

Retrieve the iterator for previous array in a multi array.

```pascal
function Prev : TIterator;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  iterator : TIntegerMultiArray.TIterator;
  
begin
  arr := TIntegerMultiArray.Create;
  
  iterator := arr.LastEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Prev;
  end;
  
  FreeAndNil(arr);
end;
```



##### Next

Retrieve the iterator for next array in a multi array.

```pascal
function Next : TIterator;
```

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  iterator : TIntegerMultiArray.TIterator;
  
begin
  arr := TIntegerMultiArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```



##### Value

To get value use Value property.

```pascal
property Value : {$IFNDEF USE_OPTIONAL}TMultiValue{$ELSE}TOptionalMultiValue{$ENDIF};
```

If iterator not have correct value returns empty [TOptionalMultiValue](#toptionalmultivalue) or raise EIndexOutOfRangeException.

###### Example

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  iterator : TIntegerMultiArray.TIterator;
  
begin
  arr := TIntegerMultiArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  	writeln(iterator.Value.Value[0]);
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```



##### Index

Get current array index.

```pascal
property Index : {$IFNDEF USE_OPTIONAL}LongInt{$ELSE}TOptionalIndex;
```

If iterator not have correct value returns empty [TOptionalIndex](#toptionalindex) or raise EIndexOutOfRangeException.

```pascal
uses
  container.multiarray, utils.functor;
 
type
  TIntegerMultiArray = {$IFDEF FPC}type specialize{$ENDIF} TMultiArray<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerMultiArray;
  iterator : TIntegerMultiArray.TIterator;
  
begin
  arr := TIntegerMultiArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  	writeln(iterator.Index);
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```