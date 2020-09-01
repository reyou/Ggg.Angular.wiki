### Custom Directives
This directive displays the discounted amount for a product. 
The selector property matches `td` elements that have a `pa-price` attribute, which is also used as an input property to receive the price that will be discounted. 

The directive exports its functionality using the `exportAs` property and provides a property called `discountAmount` whose value is set to the discount that has been applied to the product. There are two other points to note about this directive. The first is that the DiscountService object isn’t the only constructor parameters in the directive’s class.

The **KeyValueDiffers** and **ChangeDetectorRef** parameters are also dependencies that Angular will have to resolve when it creates a new instance of the directive class. These are examples of the **built-in services that Angular provides** that deliver commonly required functionality.

When Angular invokes the `ngDoCheck` method, the directive uses the key-value pair differ to see whether there has been a change. (This change direction could also have been handled by keeping track of the previous update in the directive class, but I wanted to provide an example of using the key-value differ feature.)

The directive also implements the `ngOnChanges` method so that it can respond to changes in the value of the input property. For both types of update, the `updateValue` method is called, which calculates the discounted price and assigns it to the `discountAmount` property.

![](https://i.imgur.com/hSXbN7j.png)
![](https://i.imgur.com/r4tYQwY.png)
![](https://i.imgur.com/S2m48lY.png)

### Example directive and ng-content
![](https://i.imgur.com/ky47Y5D.png)