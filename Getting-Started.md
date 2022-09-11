Welcome to soup!! Thank you for your interest in trying it out.

First, ensure you've [installed the compiler](https://github.com/dylanjtuttle/soup).

Now we can get started!

## Hello World
Let's write your first program! Create a file called `helloworld.soup` on your machine, and enter the following lines:

```
func main() returns void {
    printf("Hello, world!\n");
}
```

Now open a terminal in the same directory as your new `helloworld.soup` file and enter the following command:

```
soup helloworld.soup
```

And you should see the following output in your terminal:

```
Hello, world!
```

Congratulations! You've just written your first program in soup!!

### Explanation

So what did we just do? Let's break it down piece by piece:

```
func main() returns void {
```

- First, the `func` keyword tells the compiler that we're defining a function. A function is basically a set of instructions that we want to group together so that we can tell the computer to run them in order.

- This function, as we've specified right after the `func` keyword, is called `main`. In soup, the "main" function is a special function, because it tells the compiler that the instructions we've written inside are the very first instructions we want to run when we execute this program. Every soup file must have exactly one "main" function.

- The `()` that comes right after the `main` are specifying the 'parameters' of the function. This can be used to pass data from one function to another. Since there is nothing between the parentheses, it means that this function has no parameters. In soup, the main function is not allowed to have any parameters, since there is no data that you could pass to it.

- After the `()` we see `returns void`. Every function in soup can either return a value or not. This is a way to pass data back out of a function. After the `returns` keyword, we either specify the data type of the data that we want to return (for example, `int` or `bool`) or `void` to indicate that this function does not return anything. In soup, the main function is not allowed to return a value because there is nowhere to return that value to.

- The last thing we see on the first line is `{`. Of course, once we define a function we need to tell it what to do. The instructions we want this function to perform when we run it are contained within a set of braces `{}`.

```
    printf("Hello, world!\n");
```

- There is only one instruction we want the main function to perform, we want it to call a function. You may notice that we haven't defined a function called `printf` anywhere else in the file, so what function are we calling? In fact, the soup compiler comes with a set of functions built-in that we can call without defining them.

- Okay, so we're calling a built-in function called `printf`, but what does it do? After the name of the function that we want to call, you'll see `("Hello, world!\n")`. Inside the parentheses are 'arguments' that we are passing into the function. That may sound familiar! This built-in `printf` function has specified a string parameter (it's actually specified more than that but you can worry about that later...) that it will 'print' to the terminal, and by passing in the argument `"Hello, world!\n"`, we are telling the function to print `Hello, world!` to the terminal.

> Remember, because I was confused by this at first - you define *parameters* inside the definitions for functions, and you pass *arguments* into those functions while calling them to satisfy those parameters.

- The last thing we see on this line is a semicolon `;`. This is how we tell the compiler that we have finished specifying an instruction and are ready to move on to the next one. Every instruction in soup has to end with a semicolon, or the compiler doesn't know where one instruction ends and another begins!

```
}
```

Finally, you can see that we've now finished defining the set of instructions comprising this `main` file and we can close the brackets defining these instructions. You're all done!

## Next steps

Now that you've written and (hopefully) understand your first soup program, go forth and write some more! Reading pages like [Lexical Structure](https://github.com/dylanjtuttle/soup/wiki/Lexical-Structure), [Control Flow](https://github.com/dylanjtuttle/soup/wiki/Control-Flow), and [Built in Functions](https://github.com/dylanjtuttle/soup/wiki/Built-in-Functions) may be a good next step. Have fun!!