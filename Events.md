###  Event reference | MDN
* https://developer.mozilla.org/en-US/docs/Web/Events

### The Properties Common to All DOM Event Objects

###### type 
This property returns a string that identifies the type of event that has been triggered.
###### target 
This property returns the object that triggered the event, which will generally be the object that represents the HTML element in the DOM.
######  timeStamp 
This property returns a number that contains the time that the event was triggered,
expressed as milliseconds since January 1, 1970.

```
<tr *ngFor="let item of getProducts(); let i = index" 
(mouseover)="product.value = item.name"
[class.bg-info]="product.value == item.name">
```
```
<tr [ngClass]="getRowClass(row)"
  #transaction
  (click)="lock(row, $event)"
  [model]="row"
  ngFor="let row of rows; trackBy:rowIdentity">
</tr>
```
```
<td (mouseover)="selectedProduct = item.name">{{ i + 1 }}</td>
```
```
<input class="form-control" (input)="selectedProduct = $event.target.value"/>
```
```
<input #product class="form-control" (input)="(false)"/>
```
```
<input #product class="form-control" (keyup)="selectedProduct = product.value"/>
```
```
<input #product class="form-control" (keyup.enter)="selectedProduct = product.value"/>
```
```
<input class="form-control" (input)="selectedProduct = $event.target.value" [value]="selectedProduct || ''"/>
```
```
<button class="btn btn-primary" (click)="addProduct(newProduct)">Create</button>
```

### Using the ngModel Directive
The ngModel directive is used to simplify two-way bindings so that you don’t have to apply both an event and
a property binding to the same element. 
```
<input class="form-control" [(ngModel)]="selectedProduct" />
```
```
<input class="form-control" [(ngModel)]="newProduct.name" />
```

### The Built-in Angular Validation Attributes
###### required 
This attribute is used to specify a value that must be provided.
###### minlength 
This attribute is used to specify a minimum number of characters.
###### maxlength 
This attribute is used to specify a maximum number of characters. This type of validation
cannot be applied directly to form elements because it conflicts with the HTML5
attribute of the same name. It can be used with model-based forms, which are described
later in the chapter.
###### pattern 
This attribute is used to specify a regular expression that the value provided by the user
must match.

```
<form novalidate (ngSubmit)="addProduct(newProduct)">
    <div class="form-group">
      <label>Name</label>
      <input class="form-control" name="name" [(ngModel)]="newProduct.name" 
		required minlength="5" pattern="^[A-Za-z ]+$"/>
    </div>
    <button class="btn btn-primary" type="submit">
      Create
    </button>
  </form>
```









