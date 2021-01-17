# TArrayList 

### Table of contents

  * [About](#about)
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

#### About

TArrayList is a generic array of T which automatically increase in size. It is based on pascal's dynamic array structure.
ArrayList internally stores all data in a safe manner for strings and user-defined data structures.

```pascal
uses
  container.arraylist, utils.functor;

type
  generic TArrayList<T, BinaryCompareFunctor> = class
```

BinaryCompareFunctor is based on [utils.functor.TBinaryFunctor](https://github.com/isemenkov/pascalutils/blob/master/source/utils.functor.pas) interface and used to compare two array items in sort and search functions.



#### Create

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
  arr : TInteerArray;

begin
  arr := TIntegerArray.Create;

  FreeAndNil(arr);
end;
```



#### Insert

There are several methods to insert data to the array. 

##### Append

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
  
  arr.Append(15
  arr.Append(-598565101);
  
  FreeAndNil(arr);
end;
```



##### Prepend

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
  
  arr.Prepend('some string value');
  arr.Prepend('another string');
  
  FreeAndNil(arr);
end;
```



##### Insert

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



#### Remove

The methods to remove data from the array. 



##### Remove

Remove the entry at the specified location in a TArrayList. If the item at index doesn't exists, nothing happens.

```pascal
procedure Remove (AIndex: Cardinal);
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



##### Remove range

Remove a range of entries at the specified location in a TArrayList. If the items at indexes don't exists, nothing happens.

```pascal
procedure RemoveRange (AIndex : LongInt; ALength : LongInt);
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



##### Clear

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



#### Search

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



#### Sort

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

