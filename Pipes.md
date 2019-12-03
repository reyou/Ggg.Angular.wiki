### Title:	Angular - Pipes
  * Url:	https://angular.io/guide/pipes

### Example
![](https://i.imgur.com/RiasBzi.png)

Title:	The essential difference between pure and impure pipes in Angular and why that matters - INDEPTH  
Url:	https://indepth.dev/the-essential-difference-between-pure-and-impure-pipes-in-angular-and-why-that-matters/

So if a **pipe is pure** we know that it’s output (through transform method) is strictly determined by the input parameters. 
**If the input parameters don’t change the output won’t change.** This reasoning allows Angular to optimize the pipe and call transform method **only when input parameters change**.

But if a **pipe is impure** and has internal state the same parameters do not guarantee that same output as demonstrated with the call to impure addFn function in the first chapter. It means that **Angular is forced to trigger transform function on a pipe instance on every digest**.

