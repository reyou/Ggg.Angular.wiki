### intro
```
<div class="col-3 bg-info p-2 text-white">
      {{ categories.length }} Categories
</div>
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
*ngFor="let cat of categories"
class="btn btn-outline-primary btn-block"
[disabled]="cart.itemCount == 0"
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