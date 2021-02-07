### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
    * [Hash functions](#hashfunctions)
  * [Insert](#insert)
  * [Remove](#remove)
  * [HasValue](#hasvalue)
  * [NumEntries](#numentries)
  * [IsEmpty](#isempty)
  * [Union](#union)
  * [Intersection](#intersection)
  * [Iterate](#iterate)
    * [FirstEntry](#firstentry)
    * [TIterator](#titerator)
      * [HasValue](#hasvalue)
      * [Next](#next)
      * [Value](#value)

### About

TOrderedSet  is a set stores a collection of values.  Each value can only exist once in the set.

```pascal
uses
  container.orderedset, utils.functor;
  
type
  generic TOrderedSet<T, BinaryCompareFunctor> = class
```

BinaryCompareFunctor is based on [utils.functor.TBinaryFunctor](https://github.com/isemenkov/pascalutils/blob/master/source/utils.functor.pas) interface and used to compare two items.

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

A new ordered set can be created by call its constructor.

```pascal
constructor Create (HashFunc : THashOrderedSetFunc);
```

HashFunc is a function that generate a hash key for a TOrderedSet value.

#### Hash functions

Unit `container.orderedset` contains next hash functions:

```pascal
function HashPointer(location : Pointer) : Cardinal;
```

Generate a hash key for a pointer. The value pointed at by the pointer is not used, only the pointer itself.

```pascal
function HashInteger(location : Integer) : Cardinal;
```

Generate a hash key for an integer. The value is used to generate the key.

```pascal
function HashString(location : String) : Cardinal;
```

Generate a hash key from a string. This is the djb2 string hash function.

```pascal
function HashStringNoCase(location : String) : Cardinal;
```

Generate a hash key from a string, ignoring the case of letters. This is the djb2 string hash function.

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  
  FreeAndNil(intSet);
end;
```



### Insert

Add a value to a set.

```pascal
function Insert (Value : T) : Boolean;
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  intSet.Insert(24);
  
  FreeAndNil(intSet);
end;
```



### Remove

Remove a value from a set.

```pascal
function Remove (Value : T) : Boolean;
```

Return true if the request was successful, false if it was not possible to find the value.

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  intSet.Remove(24);
  
  FreeAndNil(intSet);
end;
```



### HasValue

Return true if a particular value is in a set.

```pascal
function HasValue (Value : V) : Boolean;
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  if intSet.HasValue(3) then
    ;
  
  FreeAndNil(intSet);
end;
```



### NumEntries

Retrieve the number of entries in a set.

```pascal
function NumEntries : Cardinal;
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  writeln(intSet.NumEntries);
    
  FreeAndNil(intSet);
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
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  if intSet.IsEmpty then
    ;
    
  FreeAndNil(intSet);
end;
```



### Union

Perform a union of two sets. A new set containing all values which are in the first or second sets, or empty set if it was not possible to allocate memory for the new set.

```pascal
function Union (OrderedSet : {$IFDEF FPC}specialize{$ENDIF} TOrderedSet<T, 
      BinaryCompareFunctor>) : {$IFDEF FPC}specialize{$ENDIF} TOrderedSet<T, 
      BinaryCompareFunctor>;
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet1, intSet2, intSet : TIntegerOrderedSet;
  
begin
  intSet1 := TIntegerOrderedSet.Create(@HashInteger);
  intSet2 := TIntegerOrderedSet.Create(@HashInteger);
  
  intSet := intSet1.Union(intSet2);
  
  FreeAndNil(intSet);
end;
```



### Intersection

Perform an intersection of two sets. A new set containing all values which are in both set, or empty set if it was not possible to allocate memory for the new set.

```pascal
function Intersection (OrderedSet : {$IFDEF FPC}specialize{$ENDIF} 
      TOrderedSet<T, BinaryCompareFunctor>) : {$IFDEF FPC}specialize{$ENDIF} 
      TOrderedSet<T, BinaryCompareFunctor>;
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet1, intSet2, intSet : TIntegerOrderedSet;
  
begin
  intSet1 := TIntegerOrderedSet.Create(@HashInteger);
  intSet2 := TIntegerOrderedSet.Create(@HashInteger);
  
  intSet := intSet1.Intersection(intSet2);
  
  FreeAndNil(intSet);
end;
```



### Iterate

It is possible to iterate for TOrderedSet values using `in` operator. Each value would present as [TOrderedSet.TIterator](https://github.com/isemenkov/libpasc-algorithms/blob/master/source/container.orderedset.pas) object.

```pascal
uses
  container.orderedset, utils.functor;
  
type
  generic TOrderedSet<T, BinaryCompareFunctor> = class
  type
    TIterator = class({$IFDEF FPC}specialize{$ENDIF} TForwardIterator<T, TIterator>)
  end;
```

[TForwardIterator](https://github.com/isemenkov/pascalutils/blob/master/source/utils.enumerate.pas) is a abstract class which provide interface for iterable object that can moves to forward side.

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  iterator : TIntegerOrderedSet.TIterator;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  for iterator in inSet do
    ;
  
  FreeAndNil(intSet);
end;
```



#### FirstEntry

Retrive the iterator for first entry in an ordered set.

```pascal
function FirstEntry : TIterator; 
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  iterator : TIntegerOrderedSet.TIterator;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  iterator := intSet.FirstEntry;
  
  FreeAndNil(intSet);
end;
```



### TIterator

#### HasValue

Return true if iterator has correct value.

```pascal
function HasValue : Boolean;
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  iterator : TIntegerOrderedSet.TIterator;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  iterator := intSet.FirstEntry;
  while iterator.HasValue do
  begin
  
  	iterator := iterator.Next;
  end;
  
  FreeAndNil(intSet);
end;
```



#### Next

Retrieve the iterator for next entry in an array list.

```pascal
function Next : TIterator;
```

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  iterator : TIntegerOrderedSet.TIterator;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  iterator := intSet.FirstEntry;
  while iterator.HasValue do
  begin
  
  	iterator := iterator.Next;
  end;
  
  FreeAndNil(intSet);
end;
```



#### Value

To get value use Value property.

```pascal
property Value : {$IFNDEF USE_OPTIONAL}V{$ELSE}TOptionalValue{$ENDIF};
```

If iterator not have correct value returns empty [TOptionalValue](#toptionalvalue) or raise EValueNotExistsException.

###### Example

```pascal
uses
  container.orderedset, utils.functor;
  
type
  TIntegerOrderedSet = {$IFDEF FPC}type specialize{$ENDIF} TOrderedSet<Integer, TCompareFunctorInteger>;

var
  intSet : TIntegerOrderedSet;
  iterator : TIntegerOrderedSet.TIterator;
  
begin
  intSet := TIntegerOrderedSet.Create(@HashInteger);
  iterator := intSet.FirstEntry;
  while iterator.HasValue do
  begin
  	writeln(iterator.Value);
  	iterator := iterator.Next;
  end;
  
  FreeAndNil(intSet);
end;
```

