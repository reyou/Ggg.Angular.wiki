### FormBuilder

The FormBuilder provides **syntactic sugar** that shortens creating instances of a `FormControl, FormGroup, or FormArray`. It reduces the amount of boilerplate needed to build complex forms.

![](https://lh3.googleusercontent.com/X8c2OzXzN1HN3pTQsPS1sfUwcgGytGb0LpClU5ElkG2AaNazXC8eMn9VFZiLYLtU0Zqf3UT1KjJMAqaWWMY4MhNkiVOO5Ke3K9A5pgMFXj3xN9bmOb3BWKmr1sighUhhYzCHKpU)

## Import
```
import { FormControl, FormGroup, FormArray, Validators } from "@angular/forms";
```

### FormGroup

### FormControl
Tracks the value and validation status of an individual form control.
This is one of the three fundamental building blocks of Angular forms, along with `FormGroup` and `FormArray`. 
It extends the `AbstractControl` class that implements most of the base functionality for accessing the value, 
validation status, user interactions and events.

### FormArray