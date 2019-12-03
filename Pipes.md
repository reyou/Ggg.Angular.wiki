### Title:	Angular - Pipes
  * Url:	https://angular.io/guide/pipes

### Example

The `PaDiscountPipe` class is a pipe that receives a price and generates a result by calling the `DiscountService.applyDiscount` method, where the service is received through the constructor. The `pure property in the @Pipe decorator` is **false**, which means that **the pipe will be asked to update its result when the value stored by the DiscountService changes**, which won’t be recognized by the Angular change-detection process.

![](https://i.imgur.com/RiasBzi.png)

Title:	The essential difference between pure and impure pipes in Angular and why that matters - INDEPTH  
Url:	https://indepth.dev/the-essential-difference-between-pure-and-impure-pipes-in-angular-and-why-that-matters/

So if a **pipe is pure** we know that it’s output (through transform method) is strictly determined by the input parameters. 
**If the input parameters don’t change the output won’t change.** This reasoning allows Angular to optimize the pipe and call transform method **only when input parameters change**.

But if a **pipe is impure** and has internal state the same parameters do not guarantee that same output as demonstrated with the call to impure addFn function in the first chapter. It means that **Angular is forced to trigger transform function on a pipe instance on every digest**.

