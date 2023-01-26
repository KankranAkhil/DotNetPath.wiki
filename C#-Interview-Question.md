1. What are Access Specifiers? What is the default access modifier in a class?
1. What is Boxing and Unboxing?
1. What is the difference between “String” and “StringBuilder”? When to use what?
1. What are the basic string operations in C#?
1. What are Nullable types?
1. Explain Generics in C#? When and why to use them?
1. How to implement Exception Handling in C#?
1. Can we execute multiple Catch blocks?
1. What is a Finally block and give an example when to use it?
1. Can we have only “Try” block without “Catch” block?
1. What is the difference between “throw ex” and “throw”?
1. What are the Loop types in C#?
1. What is the difference between “continue” and “break” statement?
1. What is the difference between Array and ArrayList (atleast 2)?
1. What is the difference between Arraylist and Hashtable?
1. What are Collections in C# and what are their types?
1. What is IEnumerable in C#?
1. What is the difference between IEnumerable and IQueryable in C#? Why to use IQueryable in sql queries?
1. What is the difference between “out” and “ref” parameters?
1. What is the purpose of “params” keyword?
1. What is a Constructor?
1. What are Extension Methods in C#? When to use them?
1. What you mean by Delegate? When to use them?
1. What are Multicast Delegates?
1. What are Anonymous Delegates in C#?
1. What are the differences between Events and Delegates?
1. What is “this” keyword in C#? When to use it?
1. What is the purpose of “using” keyword in C#?
1. What is the difference between “is” and “as” operators?
1. What is the difference between “Readonly” and “Constant” variables (atleast 3)?
1. What is “Static” class? When to use it?
1. What is the difference between “var” and “dynamic” in C#?
1. **Why String is Immutable?**

String is a reference type datatype. 

Its sequential collection of characters that is used to represent text. Strings are collection of System. Char object that value is read only.
Array data structure is used to store the string into memory in form of character array.

String test = “test”; //4 characters, every character takes 2 byte in heap.

Reasons:

* Array data type
* Security
* Thread safety 
* Caching : If two object have same value then both will point same object.
  E.g. string x=”test”; string y=”test”; //Here x and y both will point same object.

1. **What are Primitive Data Types?**

   Primitive data types are a set of basic data types from which all other data types are constructed. There are 8 primitive data types.
   Int (4 Byte), Short (2 Byte), Long (8 Byte), Byte (1 Byte), Float (4 Byte), Double (8 Byte), Char (16 bits) and Boolean (1 Byte)

1. **Value type and Reference type?**

   Value type holds a data value within its own memory space whereas reference type stores the address where value is being stored. Other words a 
   reference type contains a pointer to another memory location that holds data.


