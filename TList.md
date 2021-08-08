### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Insert](#insert)
    * [Append](#append)
    * [Prepend](#prepend) 
  * [Remove](#remove)
    * [Remove](#remove-1)
    * [Clear](#clear)
  * [Search](#search)
    * [FindEntry](#findentry)
    * [NthEntry](#nthentry) 
  * [Sort](#sort)
  * [Length](#length)
  * [IsEmpty](#isempty)
  * [Iterate](#iterate)
      * [For ... in ...](#for--in-)
    * [FirstEntry](#firstentry)
    * [LastEntry](#lastentry)  
    * [TIterator](#titerator) 
      * [HasValue](#hasvalue)
      * [Prev](#prev)
      * [Next](#next)
      * [Value](#value)
* [Additional](#additional)
  * [TFilterEnumerator](#tfilterenumerator)
  * [TAccumulate](#taccumulate)
  * [TMap](#tmap)

### About

A doubly-linked list stores a collection of values. Each entry in the list contains a link to the next entry and the previous entry. It is therefore possible to iterate over entries in the list in either direction.

```pascal
uses
  container.list, utils.functor;

type
  generic TList<T, BinaryCompareFunctor> = class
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

For non-existent values, returns a empty TOptionalValue if defined or an EValueNotExistsException is thrown.

```pascal
type
  {$IFNDEF USE_OPTIONAL}
  EValueNotExistsException = class(Exception);
  {$ENDIF}
```



### Create

A new list can be created by call its constructor. 

```pascal
constructor Create;
```

###### Example

```pascal
uses
  container.list, utils.functor;

type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;

var
  list : TIntegerList;

begin
  list := TIntegerList.Create;

  FreeAndNil(list);
end;
```



### Insert

There are several methods to insert data to the list. 

#### Append

Append a value to the end of a TList. Return true if the request was successful, false if it was not possible to add the new entry.

```pascal
function Append (AValue : T) : Boolean;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  IntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger
 
var
  list : TIntegerList;
  
begin
  list := TIntegerList.Create;
  
  list.Append(15);
  list.Append(-598565101);
  
  FreeAndNil(list);
end;
```



#### Prepend

Prepend a value to the beginning of a TList.  Return true if the request was successful, false if it was not possible to add the new entry.

```pascal
function Prepend (AValue : T) : Boolean;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  
begin
  list := TIntegerList.Create;
  
  list.Prepend(12);
  list.Prepend(-54);
  
  FreeAndNil(list);
end;
```



### Remove

The methods to remove data from the list. 



#### Remove

Remove all occurrences of a particular value from a list. Return the number of entries removed from the list.

```pascal
function Remove (AData: T) : Cardinal;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  
begin
  list := TIntegerList.Create;
  
  list.Remove(0);
  list.Remove(8);
  
  FreeAndNil(list);
end;
```



#### Clear

Remove all entries from a TList.

```pascal
procedure Clear;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  
begin
  list := TIntegerList.Create;
  
  list.Clear;
  
  FreeAndNil(list);
end;
```



### Search

The methods to find data in the list. 



#### FindEntry

Find the entry for a particular value in a list. Return [TIterator](#titerator).

```pascal
function FindEntry (AData : T) : TIterator;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.FindEntry(5);
  if iterator.HasValue then
    writeln(iterator.Value);
  
  FreeAndNil(list);
end;
```



#### NthEntry

Retrieve the entry at a specified index in a list.

```pascal
function NthEntry (AIndex : Cardinal) : TIterator;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.NthEntry(5);
  if iterator.HasValue then
    writeln(iterator.Value);
  
  FreeAndNil(list);
end;
```



### Sort

Sort the values in a TList. 

```pascal
procedure Sort;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  
begin
  list := TIntegerList.Create;
  
  list.Sort;
  
  FreeAndNil(list);
end;
```



### Length

Return TList size.

```pascal
property Length : Cardinal;
```



### IsEmpty

Return true if container is empty.

```pascal
function IsEmpty : Boolean;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  if list.IsEmpty then
    ;
  
  FreeAndNil(list);
end;
```



### Iterate

It is possible to iterate for TList values using `in` operator. Each value would present as [TList.TIterator](https://github.com/isemenkov/libpasc-algorithms/blob/master/source/container.list.pas) object.

```pascal
uses
  container.list, utils.functor;
  
type
  generic TList<T, BinaryCompareFunctor> = class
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
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  val : Integer;
  
begin
  list := TIntegerList.Create;
  
  for val in list do
    ;
  
  FreeAndNil(list);
end;
```



#### FirstEntry

Retrive the iterator for first entry in a list.

```pascal
function FirstEntry : TIterator;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.FirstEntry;
  
  FreeAndNil(list);
end;
```



#### LastEntry

Retrive the iterator for last entry in a list.

```pascal
function LastEntry : TIterator;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.LastEntry;
  
  FreeAndNil(list);
end;
```



#### TIterator

##### HasValue

Return true if iterator has correct value.

```pascal
function HasValue : Boolean;
```

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;
  
  FreeAndNil(list);
end;
```



##### Prev

Retrieve the iterator for previous entry in a list.

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.LastEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Prev;
  end;
  
  FreeAndNil(list);
end;
```



##### Next

Retrieve the iterator for next entry in a list.

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;
  
  FreeAndNil(list);
end;
```



##### Value

To get/set value use Value property.

```pascal
property Value : {$IFNDEF USE_OPTIONAL}T{$ELSE}TOptionalValue{$ENDIF};
```

If iterator not have correct value returns empty [TOptionalValue](#toptionalvalue) or raise EValueNotExistsException.

###### Example

```pascal
uses
  container.list, utils.functor;
 
type
  TIntegerList = {$IFDEF FPC}type specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
 
var
  list : TIntegerList;
  iterator : TIntegerList.TIterator;
  
begin
  list := TIntegerList.Create;
  
  iterator := list.FirstEntry;
  while iterator.HasValue do
  begin
  	writeln(iterator.Value);
    iterator := iterator.Next;
  end;
  
  FreeAndNil(list);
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