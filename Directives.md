### The Directive Lifecycle Hook Methods
#### ngOnInit 
This method is called after Angular has set the initial value for all the input
properties that the directive has declared.
#### ngOnChanges 
This method is called when the value of an input property has changed and
also just before the ngOnInit method is called.
#### ngDoCheck 
A callback method that performs change-detection, invoked after the default change-detector runs. See `KeyValueDiffers` and `IterableDiffers` for implementing custom change checking for collections.

This method is called when Angular runs its change detection process so that directives have an opportunity to update any state that isn’t directly associated with an input property.

**The problem with this code** is that the `ngDoCheck` method will be called **whenever Angular detects any kind of change in the application**. It doesn’t matter what happens or where it happens: Angular is going to have to call the `ngDoCheck` method to give the component a chance to update itself. You can minimize the amount of work that is done in the `ngDoCheck` method, but as the number of directives and components in the application increases, the number of change events and the number of calls to the `ngDoCheck` method will increase, which can **drag down the performance of the application**.

![](https://i.imgur.com/v4HZM1W.png)
![](https://i.imgur.com/PbzikhF.png)
![](https://i.imgur.com/T216Wvj.png)

#### ngAfterContentInit 
This method is called when the directive’s content has been initialized. 
#### ngAfterContentChecked 
This method is called after the directive’s content has been inspected as
part of the change detection process.
#### ngOnDestroy 
This method is called immediately before Angular destroys a directive.


### The Built-in Directives
```
<div *ngIf="expr"></div> 
```
The ngIf directive is used to include an element and its content in the HTML document if the expression evaluates
as true. The asterisk before the directive name indicates that this is a micro-template directive, as described in the
“Understanding Micro-Template Directives” sidebar.

***
````
<div [ngSwitch]="expr">
<span *ngSwitchCase="expr"></span>
<span *ngSwitchDefault></span>
</div>
````
The ngSwitch directive is used to choose between multiple elements to include in the HTML document based on the
result of an expression, which is then compared to the result of the individual expressions defined using ngSwitchCase
directives. If none of the `ngSwitchCase` values matches, then the element to which the ngSwitchDefault directive has been
applied will be used. The asterisks before the `ngSwitchCase` and `ngSwitchDefault` directives indicate they are micro-
template directives, as described in the “Understanding Micro-Template Directives” sidebar.

***
```
<div *ngFor="#item of expr"></div>
```
The ngFor directive is used to generate the same set of elements for each object in an array. The asterisk before
the directive name indicates that this is a micro-template directive, as described in the “Understanding Micro-Template
Directives” sidebar.

#### The ngFor Local Template Values
`index`, `odd`, `even`, `first`, `last`.

![](https://i.imgur.com/XiQgYBj.png)

![](https://i.imgur.com/ZRuUUBn.png)

##### trackBy (ngFor expression)
![](https://i.imgur.com/0n1sbyG.png)

***
#### ngTemplateOutlet
```
<ng-template
[ngTemplateOutlet]="myTempl">
</ngtemplate>
```
The ngTemplateOutlet directive is used to repeat a block of content in a template.

###### Example

![](https://i.imgur.com/fQcpK3w.png)

***
```
<div ngClass="expr"></div>
```
The ngClass directive is used to manage class membership.

***

```
<div ngStyle="expr"></div>
``` 
The ngStyle directive is used to manage styles applied directly to elements (as opposed to applying styles through classes).


### The Angular Style Bindings
![](https://i.imgur.com/Gqh5gHu.png)
```
<div [style.myStyle]="expr"></div> 
```
This is the standard property binding, which is
used to set a single style property to the result of the
expression.

***

```
<div [style.myStyle.units]="expr"></div> 
```
This is the special style binding, which allows the units
for the style value to be specified as part of the target.

***

```
<div [ngStyle]="map"></div> 
```
This binding sets multiple style properties using the
data in a map object.

**Example**:
![](https://i.imgur.com/Z8KULqn.png)

***

### The Angular Class Bindings
`<div [class]="expr"></div>` This binding evaluates the expression and uses the result to
replace any existing class memberships.
```
<div class="text-white m-2">
  <div [class]="getClasses(1)">
    The first product is {{ model.getProduct(1).name }}.
  </div>
  <div [class]="getClasses(2)">
    The second product is {{ model.getProduct(2).name }}
  </div>
</div>
```
![](https://i.imgur.com/0Wlqccl.png)

***

`<div [class.myClass]="expr"></div>` This binding evaluates the expression and uses the result to set
the element’s membership of myClass.
```
<div [class]="getClasses(1)">
The first product is {{ model.getProduct(1).name }}.
</div>

<div
class="p-2"
[class.bg-success]="model.getProduct(2).price < 50"
[class.bg-info]="model.getProduct(2).price >= 50"
>
The second product is {{ model.getProduct(2).name }}
</div>
```
![](https://i.imgur.com/0Wlqccl.png)

***

`<div [ngClass]="map"></div>` This binding sets class membership of multiple classes using
the data in a map object.

![](https://i.imgur.com/ILDEbfj.png)

### The Angular Brackets
`[target]="expr"` The square brackets indicate a one-way data binding where data flows from the
expression to the target. The different forms of this type of binding are the topic of
this chapter.

`{{expression}}` This is the string interpolation binding, which is described in the “Using the
String Interpolation Binding” section.
```
<div [ngClass]="'text-white m-2 p-2 ' + getClasses()">
  Name: {{ model.getProduct(1)?.name || "None" }}
</div>
```
![](https://i.imgur.com/dIrK2nA.png)

`(target) ="expr"` The round brackets indicate a one-way binding where the data flows from the
target to the destination specified by the expression. This is the binding used to
handle events.

`[(target)] ="expr"` This combination of brackets—known as the banana-in-a-box—indicates a
two-way binding, where data flows in both directions between the target and the
destination specified by the expression.

### The Angular Property Bindings
`[property]` This is the standard property binding, which is used to set a property on the JavaScript
object that represents the host element in the Document Object Model (DOM), as
described in the “Using the Standard Property and Attribute Bindings” section.
```
<input class="form-control" [value]="model.getProduct(1)?.name || 'None'" />
```
```
<div
  [ngClass]="'text-white m-2 p-2 ' + getClasses()"
  [textContent]="'Name: ' + (model.getProduct(1)?.name || 'None')"
></div>
```
![](https://i.imgur.com/dIrK2nA.png)

`[attr.name]` This is the attribute binding, which is used to set the value of attributes on the host
HTML element for which there are no DOM properties, as described in the “Using the
Attribute Binding” section.
```
<table class="table table-sm table-bordered table-striped mt-2">
  <tr>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
  </tr>
  <tr>
    <td [attr.colspan]="model.getProducts().length">
      {{ model.getProduct(1)?.name || "None" }}
    </td>
  </tr>
</table>
```
![](https://i.imgur.com/MviwXFA.png)

`[class.name]` This is the special class property binding, which is used to configure class membership
of the host element, as described in the “Using the Class Bindings” section.

`[style.name]` This is the special style property binding, which is used to configure style settings of the
host element, as described in the “Using the Style Bindings” section.

### The Basic Built-in Angular Directives
`ngClass` This directive is used to assign host elements to classes, as
described in the “Setting Classes and Styles” section.
```
<div [ngClass]="getClasses()">
  Hello, World.
</div>
<div [ngClass]="'text-white m-2 p-2 ' + getClasses()">
  Hello, World.
</div>
```

`ngStyle` This directive is used to set individual styles, as described in
the “Setting Classes and Styles” section.

`ngIf` This directive is used to insert content in the HTML document
when its expression evaluates as true.

`ngFor` This directive inserts the same content into the HTML
document for each item in a data source.

`ngSwitch ngSwitchCase ngSwitchDefault` These directives are used to choose between blocks of content
to insert into the HTML document based on the value of the
expression.

`ngTemplateOutlet` This directive is used to repeat a block of content.

### intro
```
<div class="col-3 bg-info p-2 text-white">
      {{ categories.length }} Categories
</div>
```
```
<div class="bg-primary p-2 text-white" 
[class.bg-warning]="editing"
[class.text-dark]="editing">
```
Most of the elements control the layout and appearance of the content. The most important change is
the addition of an Angular **data binding expression**.
```
<div *ngFor="let product of products" class="card m-1 p-1 bg-light"></div>
```
The syntax for applying **pipes** can be a little awkward, but the expression in this binding tells Angular
to format the price property of the current product using the currency pipe, with the currency conventions
from the United States.
```
<span class="badge badge-pill badge-primary float-right">
      {{ product.price | currency: "USD":"symbol":"2.2-2" }}
</span>
```
### span
```
<span *ngIf="cart.itemCount > 0">
  {{ cart.itemCount }} item(s)
  {{ cart.cartPrice | currency: "USD":"symbol":"2.2-2" }}
</span>
```
### button
```
<button
class="btn btn-sm btn-warning" 
[routerLink]="['/admin/main/products/edit', p.id]">
```
```
<button class="btn btn-outline-info btn-block"
routerLink="/admin/main/orders"
routerLinkActive="active">
```
```
<button
*ngFor="let cat of categories"
class="btn btn-outline-primary btn-block"
[disabled]="cart.lines.length == 0 && connected"
[class.active]="cat == selectedCategory"
(click)="changeCategory(cat)" >
```
![](https://i.imgur.com/wReLGpa.png)
![](https://i.imgur.com/L9UF9W2.png)

### select
```
<select
class="form-control"
[value]="productsPerPage"
(change)="changePageSize($event.target.value)"
>
<option value="3">3 per Page</option>
<option value="4">4 per Page</option>
<option value="6">6 per Page</option>
<option value="8">8 per Page</option>
</select>
```

### input/number
```
<input
type="number"
class="form-control-sm"
style="width:5em"
[value]="line.quantity"
(change)="cart.updateQuantity(line.product, $event.target.value)" />
```

### form
![](https://i.imgur.com/hXozInB.png)

```
<form
  *ngIf="!orderSent"
  #form="ngForm"
  novalidate
  (ngSubmit)="submitOrder(form)"
  class="m-2"
>
```
```
<div class="form-group">
  <label>Name</label>
  <input
    class="form-control"
    #name="ngModel"
    name="name"
    [(ngModel)]="order.name"
    required />
  <span *ngIf="submitted && name.invalid" class="text-danger">
      Please enter your name
  </span>
</div>
```
```
...
<div class="text-center">
    <button class="btn btn-secondary m-1" routerLink="/cart">Back</button>
    <button class="btn btn-primary m-1" type="submit">Complete Order</button>
  </div>
</form>
```

**\SportsStore\src\app\store\checkout.component.ts**
```
export class CheckoutComponent {
  orderSent: boolean = false;
  submitted: boolean = false;
  constructor(public repository: OrderRepository, public order: Order) {}
  submitOrder(form: NgForm) {
    this.submitted = true;
    if (form.valid) {
      this.repository.saveOrder(this.order).subscribe(order => {
        this.order.clear();
        this.orderSent = true;
        this.submitted = false;
      });
    }
  }
}
```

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