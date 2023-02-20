**This is currently a work in progress that is being written as I work on the compiler. I will try to make sure I don't have outdated info but writing out all the information I've learned takes time and there are parts of the compiler I haven't written yet. I will update the document as able and as time permits.**
# Journey through making this compiler
**Disclaimer:** I'm not a compiler developer and I'm doing this in about as hard a way as possible for a reason. I wanted full control over both the source code for the compiler and the output that is being created. As such, despite there being tools like LLVM that are written by people much smarter than me, I figured I would take a chance to chronicle my journey from never writing a compiler to an end result. Hopefully this will serve as a good starting point for future developers who are looking to make a compiler in the future

# Some key terms
* Lexer: A part of a compiler that takes in source code and tokenizes the data.
* Token: A piece of data that represents a character or primitive building block of the programming language. One example would be like `Token(INTEGER, 3, 0, 0)` where `Token` is the class, `INTEGER` is the type, `3` is the value, and the `0`'s represent the position in the programming language for debugging purposes. Don't worry if you don't get tokens yet, there is a whole section on their design and implementation.
* Parser: The code that (in the case of my language), transforms the tokens to an AST to be compiled.
* AST: Abstract Syntax Tree. A representation of the programming language's logical execution of the code. It starts with a root node that has some number of children nodes that can be traversed to produce the output machine code
* Compiler: The whole program that actually takes in source code and produces machine code that your computer can understand

# So what's the language?
Well this language will be similar to C++. Don't worry if you don't know any C++ because you started on Python or some other language, I'm not a C/C++ developer either so this will _NOT_ be an intro to the language, nor will I expect people to be experts on them. The syntax will look awfully similar and the concept of using pointers (more to come in the memory management section) will give an advantage if you know them, but it is not a prerequisite.

If you've ever written in a language like Python, you might be familiar with indent spacing like this:
```python
x = 0
while x < 10:
    print(x)
    x += 1
```
where this program will print the value of `x` as it loops up from zero to ten.

In contrast, Java uses a syntax more like this:
```java
for (int i = 0; i < 10; ++i) {
    System.out.println(i);
}
```
The code in the loop is also indented but the body of the loop is wrapped in curly braces (these things `{}`). I've been burned by over or under indentation in Python so I wanted to use a similar syntax with the curly braces to ensure I could easily parse logical blocks of code.

The follow is doing the same thing in Katana for comparison:
```
int16 x = 0
loopUp(10) {
    print(x);
    x = x + 1;
}
```
Don't worry about the keyword `loopUp` as it's a method specifically designed for my language but make note of the syntax. Each logical unit of work ends with a semicolon and bodies of code are wrapped in curly braces. There are lots of other nuances to the language like declaring types on variables that something like Python doesn't do (see API for a full list of this information) but we have a syntax in mind and can understand the style and create rules for our compiler as a result.

# What's next?
Well, now we can code. You can't just sit down and will an object into existence without knowing you want an object right? It's the same for a programming language. If someone says "write me a programming language" you might need to define some basic rules first, otherwise how do you know what to write? Our rules will be simple to start:
1. Have a starting point or entry point for the programming language.
2. Do some basic mathematics of adding two numbers
3. Print data to the screen

There will be more advanced topics like function definitions and memory manage later on, but I want to walk you through bite sized pieces because you can't build a great house without a sturdy foundation. By learning how to parse out very simple things, we can build a simple set of rules that can be iterated upon to create more complex rules. It was in this way I went through learning how to write a compiler and hopefully it will serve the next group of developers just as well.