Let's make the canonical ["Hello, World"](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) program. 

Before we start I'd like to include a quote from a past CS50x lecture, try to keep it in mind that you are not expected to retain any of this first time around. I am simply planting the seeds.

> Getting an education \[ in this field \] is like trying to drink from a fire hose. Which is to say there's going to be so much information, like so much new stuff that certainly on any given day of the week, you're not going to be able to absorb all of it that first time around. But at the end of the day, it's through that challenge, putting the time in, that the returns are therefore just so much higher ...
- David J. Malan

First, ensure you have a compatible C compiler. You can find a list [here](https://en.wikipedia.org/wiki/List_of_compilers#C_compilers), if you don't know which to pick, go with [GCC, the GNU Compiler Collection](https://gcc.gnu.org/).

Next, it's important you have a nice text editor to work in. Some programmers will say you should absolutely be working in something very barebones and simple like notepad or nano for example. On the other side you will have some saying you need a full blown [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment). At the end of the day it's really your choice. Personally? I recommend [VSCode](https://code.visualstudio.com/) until you realize you need something more powerful or more minimal based on your use cases.

Assuming you have a text editor ready to go, let's dissect the classic "Hello, World!" program.

First, create a text file with a name of your choosing, I will go with `hello.c`.
Ensure the file extension is `.c`, or your compiler may throw an error.

Next copy the code below into your text editor.

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

Let's ensure the code we've written works, then we'll go over why it works and some of the gritty details many entry level courses skip over.

To actually run our program we need to run some commands in our terminal first.
Ensure you are in the directory with your `hello.c` file, then run the following commands.

Windows:

```
gcc hello.c
./a.exe
```

1. Provide `gcc` an input file, specifically your source file to the "Hello, World!" program.
2. Run `./a.exe`.

Linux:

```
gcc hello.c
chmod +x a.out
./a.out
```

1. Provide `gcc` an input file, in this case your source file to the "Hello, World!" program.
2. Add the executable permission with `chmod` to indicate this file is able to be ran.
3. Run `./a.out`.

If everything works as expected, in your terminal you should see the phrase, "Hello, World!".

Okay that's great and all but copying and pasting doesn't help anyone, what are you really doing here?

Let's get a good idea of what this does, line by line.

> `Line 1: #include <stdio.h>` 
> 
> In this line we use a [pre-processor directive](https://cplusplus.com/doc/tutorial/preprocessor/) which is just a fancy way of saying that we are instructing the compiler to do something before it processes our source code. 
> 
> In this case we are "including" a file, `<stdio.h>`, the angle brackets indicate it will search our system in standard directories for the file we are looking for depending on the user environment. Instead of angle brackets, double quotes can be used to specify files within the current directory.

> `Line 2: int main()`
> 
> Here we declare a function, when we say declare it means that we make our program aware that something exists. 
> 
> A function is simply a reusable piece of code, when it is mentioned in other parts of the program it will run its code again. 
> 
> So what does `int` mean?  In the C programming language and many other languages `int` is a "reserved keyword", a reserved keyword is a word that the language understands, in specific contexts it holds meaning and can be used to altar the program.
> 
> Additionally, `int` is what we call a data type, a primitive data type to be exact.  
> A primitive data type is a very simple construct that can be used to create more complex types and model concepts.
> 
> So what is an `int` really? It's quite simple, It's short for integer, which is to just say a whole number with no fractional part.
> 
> But what's it doing in front of `main`? When placed in front of a function's name, it indicates that the function should return a value. Like in math, functions are a way to take a set of inputs and return an output. So in programming we can do something like take in 0 inputs and produce 0 outputs, or take in 2 inputs and produce 1 output, or even take in 3 inputs and produce 0 outputs. This is the general idea, and it can be used to create complex programs.
> 
> In our case, our `main` function takes in 0 or optionally more inputs, and produces 1 output. In C, the `main` function is special. It's the ["entry point"](https://en.wikipedia.org/wiki/Entry_point) to our program which means it is handled specially, it is the first function that is called when it is executed.
>
> Now that we've cleared that up we can go over why `main` returns an `int` at all, the return value for `main` is the exit code of the application, it determines if the program executed successfully.
> 
> It's standard to use 0 for a successful exit, and a non-zero exit code for a failed exit. 
> 
> Note: functions should enclose their code within curly braces to be considered valid.

> `Line 3: printf("Hello, World!\n");`
> On this line we call our first function, `printf`, this function is part of the C standard library.
> This was imported from `<stdio.h>`, without that include directive our code would fail.
> Writing text to the console is surprisingly complicated so for the sake of everyone involved I will not be covering it. But you can read more about how it works [here](https://en.cppreference.com/w/c/io/fprintf.html). Essentially though you are printing to something called [stdout (standard out)](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_(stdout)), which is usually going to be the invoking terminal. 
> 
> Finally we conclude our statement with a semi-colon (`;`), this is what's called a delimiter. Which is a fancy way of saying that we are separating statements and saying that our code ends on this line. 

> `Line 4: return 0;`
> We indicate the application has returned successfully!

- Isabelle Hall - 12/8/2025