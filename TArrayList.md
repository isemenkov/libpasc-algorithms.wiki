### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Insert](#insert)
    * [Append](#append)
    * [Prepend](#prepend) 
	* [Insert](#insert)
  * [Remove](#remove)
    * [Remove](#remove-1)
    * [Remove range](#remove-range)
    * [Clear](#clear)
  * [Search](#search)
  * [Sort](#sort)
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
* [Additional](#additional)
     * [TFilterEnumerator](#tfilterenumerator)
     * [TAccumulate](#taccumulate)
     * [TMap](#tmap)

### About

TArrayList is a generic array of T which automatically increase in size. It is based on pascal's dynamic array structure.
ArrayList internally stores all data in a safe manner for strings and user-defined data structures.

```pascal
uses
  container.arraylist, utils.functor;

type
  generic TArrayList<T, BinaryCompareFunctor> = class
```
BinaryCompareFunctor is based on [utils.functor.TBinaryFunctor](https://github.com/isemenkov/pascalutils/blob/master/source/utils.functor.pas) interface and used to compare two array items in sort and search functions.



### TOptionalValue

If macro `{$USE_OPTIONAL}` is defined, then all methods return a [TOptionalValue](https://github.com/isemenkov/pascalutils/blob/master/source/utils.optional.pas) wrapper, otherwise T. 

```pascal
uses
  utils.optional;

type
  TOptionalValue = {$IFDEF FPC}specialize{$ENDIF} TOptional<T>;
```

For non-existent values, returns a empty TOptionalValue if defined or an EIndexOutOfRangeException is thrown.

```pascal
type
  {$IFNDEF USE_OPTIONAL}
  EIndexOutOfRangeException = class(Exception);
  {$ENDIF}
```



### Create

A new array can be created by call its constructor. It is also possible to reserve memory for items by the first argument.

```pascal
constructor Create (ALength : Cardinal = 0);
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;

type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;

var
  arr : TIntegerArray;

begin
  arr := TIntegerArray.Create;

  FreeAndNil(arr);
end;
```



### Insert

There are several methods to insert data to the array. 

#### Append

Append a value to the end of a TArrayList. Return true if the request was successful, false if it was not possible to add the new entry.

```pascal
function Append (AValue : T) : Boolean;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  IntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.Append(15);
  arr.Append(-598565101);
  
  FreeAndNil(arr);
end;
```



#### Prepend

Prepend a value to the beginning of a TArrayList.  Return true if the request was successful, false if it was not possible to add the new entry.

```pascal
function Prepend (AValue : T) : Boolean;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.Prepend(12);
  arr.Prepend(-54);
  
  FreeAndNil(arr);
end;
```



#### Insert

Insert a value at the specified index in a TArrayList. The index where the new value can be inserted is limited by the size of  the array. Returns true if successful, else false (due to an invalid index or if it was impossible to add the more entry).

```pascal
function Insert (AIndex : LongInt; AData : T) : Boolean;
```

###### Examples

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.Insert(0, 25);
  arr.Insert(1, -36);
  
  FreeAndNil(arr);
end;
```



### Remove

The methods to remove data from the array. 

#### Remove

Remove the entry at the specified location in a TArrayList. If the item at index doesn't exists, nothing happens and returns false.

```pascal
function Remove (AIndex: Cardinal) : Boolean;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.Remove(0);
  arr.Remove(8);
  
  FreeAndNil(arr);
end;
```



#### Remove range

Remove a range of entries at the specified location in a TArrayList. If the items at indexes don't exists, nothing happens and returns false.

```pascal
function RemoveRange (AIndex : LongInt; ALength : LongInt) : Boolean;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.RemoveRange(0, 5);
  
  FreeAndNil(arr);
end;
```



#### Clear

Remove all entries from a TArrayList.

```pascal
procedure Clear;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.Clear;
  
  FreeAndNil(arr);
end;
```



### Search

Find the index of a particular value in a TArrayList. Return the index of the value if found, or -1 if not found.

```pascal
function IndexOf (AData : T) : Integer;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  writeln(arr.IndexOf(5));
  
  FreeAndNil(arr);
end;
```



### Sort

Sort the values in a TArrayList. 

```pascal
procedure Sort;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.Sort;
  
  FreeAndNil(arr);
end;
```



### Value

To get/set value for a TArrayList use Value property.

```pascal
property Value [AIndex : LongInt] : {$IFNDEF USE_OPTIONAL}T{$ELSE}TOptionalValue{$ENDIF};
```

If index not exists returns empty [TOptionalValue](#toptionalvalue) or raise EIndexOutOfRangeException.

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  
  arr.Value[0] := 12;
  writeln(arr.Value[0]);
  
  FreeAndNil(arr);
end;
```



### Length

Get TArrayList size.

```pascal
property Length : LongInt;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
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
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  
begin
  arr := TIntegerArray.Create;
  if arr.IsEmpty then
    ;
  
  FreeAndNil(arr);
end;
```



### Iterate

It is possible to iterate for TArrayList values using `in` operator. Each value would present as [TArrayList.TIterator](https://github.com/isemenkov/libpasc-algorithms/blob/master/source/container.arraylist.pas) object.

```pascal
uses
  container.arraylist, utils.functor;
  
type
  generic TArrayList<T, BinaryCompareFunctor> = class
  type
    TIterator = class({$IFDEF FPC}specialize{$ENDIF} TBidirectionalIterator<T, TIterator>)
  end;
```

[TBidirectionalIterator](https://github.com/isemenkov/pascalutils/blob/master/source/utils.enumerate.pas) is a abstract class which provide interface for iterable object that can moves to both sides.



#### For ... in ...

Use for ... in ... operator for iterates over container items.

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  val : Integer;
  
begin
  arr := TIntegerArray.Create;
  
  for val in arr do
    ;
  
  FreeAndNil(arr);
end;
```



#### FirstEntry

Retrive the iterator for first entry in an array list.

```pascal
function FirstEntry : TIterator;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  iterator : TIntegerArray.TIterator;
  
begin
  arr := TIntegerArray.Create;
  
  iterator := arr.FirstEntry;
  
  FreeAndNil(arr);
end;
```



#### LastEntry

Retrive the iterator for last entry in an array list.

```pascal
function LastEntry : TIterator;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  iterator : TIntegerArray.TIterator;
  
begin
  arr := TIntegerArray.Create;
  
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
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  iterator : TIntegerArray.TIterator;
  
begin
  arr := TIntegerArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```



##### Prev

Retrieve the iterator for previous entry in an array list.

```pascal
function Prev : TIterator;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  iterator : TIntegerArray.TIterator;
  
begin
  arr := TIntegerArray.Create;
  
  iterator := arr.LastEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Prev;
  end;
  
  FreeAndNil(arr);
end;
```



##### Next

Retrieve the iterator for next entry in an array list.

```pascal
function Next : TIterator;
```

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  iterator : TIntegerArray.TIterator;
  
begin
  arr := TIntegerArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```



##### Value

To get/set value use Value property.

```pascal
property Value : {$IFNDEF USE_OPTIONAL}T{$ELSE}TOptionalValue{$ENDIF};
```

If iterator not have correct value returns empty [TOptionalValue](#toptionalvalue) or raise EIndexOutOfRangeException.

###### Example

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  iterator : TIntegerArray.TIterator;
  
begin
  arr := TIntegerArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  	writeln(iterator.Value);
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```



##### Index

Get current item index.

```pascal
property Index : {$IFNDEF USE_OPTIONAL}LongInt{$ELSE}TOptionalIndex;
```

If iterator not have correct value returns empty [TOptionalIndex](#toptionalindex) or raise EIndexOutOfRangeException.

```pascal
uses
  container.arraylist, utils.functor;
 
type
  TIntegerArray = {$IFDEF FPC}type specialize{$ENDIF} TArrayList<Integer, TCompareFunctorInteger>;
 
var
  arr : TIntegerArray;
  iterator : TIntegerArray.TIterator;
  
begin
  arr := TIntegerArray.Create;
  
  iterator := arr.FirstEntry;
  while iterator.HasValue do
  begin
  	writeln(iterator.Index);
    iterator := iterator.Next;
  end;
  
  FreeAndNil(arr);
end;
```



### Additional

#### TFilterEnumerator

Class provides filtering enumerator by [TUnaryFunctor](https://github.com/isemenkov/pascalutils/wiki/TUnaryFunctor). 

*More details read on* [wiki page](https://github.com/isemenkov/pascalutils/wiki/TFilterEnumerator).



#### TAccumulate

Accumulate iterable object data using functor.

*More details read on* [wiki page](https://github.com/isemenkov/pascalutils/wiki/TAccumulate).



#### TMap

Map applying the given functor to each item of a given iterable object.

*More details read on* [wiki page](https://github.com/isemenkov/pascalutils/wiki/TMap).

