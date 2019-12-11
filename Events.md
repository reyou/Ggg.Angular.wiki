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
### The Angular Form Validation Classes
###### ng-untouched / ng-touched 
An element is assigned to the `ng-untouched` class **if it has not been visited** by
the user, which is typically done by **tabbing through the form fields**. Once the
user has visited an element, it is added to the `ng-touched class`.

###### ng-pristine / ng-dirty 
An element is assigned to the `ng-pristine` class **if its contents have not been
changed** by the user and to the `ng-dirty` class otherwise. **Once the contents
have been edited**, an element remains in the `ng-dirty` class, even if the user
then returns to the previous contents.

###### ng-valid / ng-invalid 
An element is assigned to the `ng-valid` class **if its contents meet the
criteria defined by the validation rules** that have been applied to it and to the
`ng-invalid` class otherwise.

![](https://i.imgur.com/EZTALe8.png)

### The Validation Object Properties

**path** This property returns the name of the element.
**valid** This property returns true if the element’s contents are valid and false otherwise.
**invalid** This property returns true if the element’s contents are invalid and false otherwise.
**pristine** This property returns true if the element’s contents have not been changed.
**dirty** This property returns true if the element’s contents have been changed.
**touched** This property returns true if the user has visited the element.
**untouched** This property returns true if the user has not visited the element.
**errors** This property returns an object whose properties correspond to each attribute for which
there is a validation error.
**value** This property returns the value of the element, which is used when defining custom
validation rules, as described in the “Creating Custom Form Validators” section.

### The Angular Form Validation Error Description Properties
**required** This property returns true if the required attribute has been applied
to the input element. This is not especially useful because this can be
deduced from the fact that the required property exists.
**minlength.requiredLength** This property returns the number of characters required to satisfy the
minlength attribute.
**minlength.actualLength** This property returns the number of characters entered by the user.
**pattern.requiredPattern** This property returns the regular expression that has been specified using
the pattern attribute.
**pattern.actualValue** This property returns the contents of the element.

### Register Message Handler
![](https://i.imgur.com/qyxWQs9.png)

### Using Subject instead of Message Handler
![](https://i.imgur.com/Oks0bHo.png)