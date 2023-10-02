
# Data Objects

All of the data objects are treated slightly differently the the previously mentioned data types.


## Beyond Strings and Numbers

When you use a boolean, string, or number type.  It's value is copied when pushed onto the stack.  It's copied when it is popped off and written to a variable.  Most operations with these values involve a copy at some point.

The other supported data types are a bit different.  When you create an instance of one of these you are actually creating a reference to an object in memory.  It is the reference that is copied around instead of the data object itself.  The references are counted, so if a data object is refereed in multiple places, both references point to the same object.  So, if you change a data object in one place it is updated in both.

In fact, the data object is not freed until all references to the object are lost.


## Arrays

Starting with arrays.  An array is a simple list of values.  Each slot of the array can refer to an entirely different data type.  Let's start by creating an array that has 3 slots and is stored in the variable `my_array`

```
>> 3 [].new variable! my_array
ok

>>
```

Now lets we read the first value out of the array as it is now.

```
>> my_array @ [ 0 ]@ .cr
0
ok

>>
```

Notice how we used `[ ]@` syntax to pass the index and ask for a read?  Also notice how we had to do a variable read to get the array itself onto the stack before it could be accessed.

There is a simpler syntax to make this kind of variable access easier. `[ ]@@`.  The double `@@` indicates read from a variable and then read from the array.  So the previous example could have been written as:

```
>> my_array [ 0 ]@@ .cr
0
ok

>>
```

Choosing between `[ ]@` and `[ ]@@` is a matter of taste and circumstance.  If through the effects of other words in your statement you know that an array will be left on the top of the stack without a variable access then you definitely need to use `[ ]@`.


Writes are similar, and they involve `[ ]!`, and `[ ]!!` much like read.  Given that, let's write `2048` to the second slot.

```
>> 2048 my_array [ 1 ]!!
ok

>> my_array [ 1 ]@@
2048
ok

>>
```

You can also display the whole array at once:

```
>> my_array @ .cr
[ 0 , 2048 , 0 ]
ok

>>
```

Instead of filling in an array one entry at a time, you can also define the whole array upfront.  Notice in this example the spacing used.  Spaces are required before and after the brackets `[ ]` and the commas ` , ` otherwise the syntax element is not recognized by the interpreter.

```
>> [ 1024 , 2048 , 4096 ] my_array !
ok

>> my_array @ .cr
[ 1024 , 2048 , 4096 ]
ok

>> my_array [ 2 ]@@ .cr
4096
ok

>>
```

### Array words

| Word                   | Description                                      |
|------------------------|--------------------------------------------------|
| `[].new`               | Create a new array of n elements.                |
| `[].size@`             | Get the current size of an array.                |
| `[].size!`             | Grow or shrink the array to a new size.          |
| `[].size@@`            | Get the current size of an array variable.       |
| `[].size!!`            | Grow or shrink the array variable to a new size. |
| `[].size++!`           | Grow the array by one item.                      |
| `[].size++!!`          | Grow the array by one item.                      |
| `[].+`                 | Append a second array onto the end of the first. |
| `array [ index ]@`     | Read from an array at index position.            |
| `variable [ index ]@@` | Read from an array variable at index position.   |
| `array [ index ]!`     | Write to an array at index position.             |
| `variable [ index ]!!` | Write to an array variable at index postion.     |


## Hash-Tables

Hash tables allow you to associate keys with values.  The overall syntax structure is very similar to that of arrays except instead of a numeric index you can use any value type as a key.

Creating a hash table you do not need to specify the initial size.  The initial size is always 0.

```
>> {}.new variable! my_hash
ok

>>
```

With this hash table we can add some values.

```
>> "world" my_hash { "hello" }!!
ok

>> "bar" my_hash { "foo" }!!
ok

>>
```

We can also query the table and read values back out of it.

```
>> my_hash { "hello" }@@ .cr
world
ok

>>
```

Like with arrays you can also print out the entire hash table.

```
>> my_hash @ .cr
{
    hello -> world
    foo -> bar
}
ok

>>
```

The expression before the `->` is the key.  The expression after is the value.

Structures can also be constructed one shot just like with the array syntax.  So, to recreate the previous hash table you use the `->` operator to separate key from value and you also use space separated commas to keep the entries distinct from each other.

```
>> { "Hello" -> "world" , "foo" -> "bar" } variable! my_hash
ok

>> my_hash @ .cr
{
    hello -> world
    foo -> bar
}
ok

>>
```

### Hash table words

| Word                   | Description                                      |
|------------------------|--------------------------------------------------|
| `{}.new`               | Create a new and empty hash table.               |
| `{}?`                  | Is a kew in the hash table?                      |
| `{}??`                 | Is a key in the hash table variable?             |
| `{}.+`                 | Append a hash table into another one.            |
| `word {}.iterate`      | Call a word for every entry in the hash table.  Value and key is pushed for each entry. |
| `table { key }@`       | Read a value from the given hash table.          |
| `variable { key }@@`   | Read a value from the hash table variable.       |
| `table { key }!`       | Write a value to the the hash table.             |
| `variable { key }!!`   | Write a value to the hash table variable.        |


## Structures

Structures are a custom data object where you get to define your own custom fields and override the default constructor.  You define a structure by giving the structure a name and it's fields their own names.

So, to define a structure named `foo` and fields `a`, `b`, and `c`:

```
>> # foo a b c ;
ok

>>
```

This defines a few words automatically.

| Word       | Description                                 |
|------------|---------------------------------------------|
| `foo.new`  | Create a default instance of the structure. |
| `foo.a`    | Push the index of filed `a` onto the stack. |
| `foo.b`    | Push the index of filed `b` onto the stack. |
| `foo.c`    | Push the index of filed `c` onto the stack. |


### Structure read and write words.

The words `#@`, `#!`, `#@@`, and `#!!` exist to read and write values to/from the structure.  So to create a new strure and write to field `b` we write:

```
>> foo.new variable! my_foo
ok

>> 50 foo.a my_foo #!!
ok

>> foo.a my_foo #@@ .cr
50
ok

>>
```

> Note that it is under consideration to expand the number of words created to include words that will read and write from fields directly.  `<struct>.<field>@`, `<struct>.<field>@@`, `<struct>.<field>!`, `<struct>.<field>!!` For example to read and write field a using these words:

```
>> 22 my_foo foo.a!!
ok

>> my_foo foo.a@@
22
ok

>>
```

There is also a structure creation syntax just like with arrays and hash tables.  So to init all 3 fields in `foo`:

```
>> #.new foo { a -> 1 , b -> 2 , c -> 3 } variable! my_foo
ok

>> my_foo @ .cr
# foo a: 1 b: 2 c: 3 ;
ok

>>
```


### Structure words

| Word                              | Description                                                |
|-----------------------------------|------------------------------------------------------------|
| `#@`                              | Read a field from a structure.                             |
| `#@@`                             | Read a field from a structure variable.                    |
| `#!`                              | Write a value to a structure field.                        |
| `#!!`                             | Write a value to a structure variable's field.             |
| `<word> #.iterate`                | Given a word call it for each structure member.            |
| `#.new <name> { <initializers> }` | Create a new instance of a structure with specific values. |


## Byte-Buffers
