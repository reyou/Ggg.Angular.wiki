### intro
This is like C# namespaces. `NgModule` is a way to `organize your dependencies` for 
1. the compiler and 
2. dependency injection.

### example
```
import { NgModule } from "@angular/core";
import { BrowserModule } from "@angular/platform-browser";
import { FormsModule } from "@angular/forms";
import { ModelModule } from "../model/model.module";
import { StoreComponent } from "./store.component";
import { CounterDirective } from "./counter.directive";
/* The @NgModule decorator configures the module, using the 
imports property to tell Angular that the store module depends on 
the model module as well as BrowserModule and FormsModule, 
which contain the standard Angular features for web applications 
and working with HTML form elements. The decorator uses the declarations 
property to tell Angular about the StoreComponent class, which the 
exports property tells Angular can be also used in other parts of the application, 
which is important because it will be used by the root module. */
@NgModule({
  imports: [ModelModule, BrowserModule, FormsModule],
  declarations: [StoreComponent, CounterDirective],
  exports: [StoreComponent]
})
export class StoreModule {}
```

### imports (modules)
makes the **exported declarations** of other modules **available in the current module**.
Angular's `@NgModule()` `imports` and TypeScript `import` are entirely different concepts.

### declarations (components, directives, pipes)
“declarations” is for things you’ll use in your **templates**: mainly **components** (~ views: the classes displaying data), but also directives and pipes.

are to make directives (including components and pipes) from the current module **available** to other directives **in the current module**. Selectors of **directives, components or pipes** are only matched against the HTML if they are declared or imported. **Everything inside declarations knows each other**. 

### exports 
makes the **components, directives, and pipes** **available** in modules **that add this module to imports**. exports can also be used to re-export modules such as CommonModule and FormsModule, which is often done in shared modules.

### providers (services)
“providers” is for **services** (~ models: the classes getting and handling data). 
Since **Angular 6**, services don’t need to be registered in a module anymore. The use of “providers” in a `NgModule` is now limited to overriding existing services.

Providers are to **make services and values known to DI** (dependency injection). They are added to the **root scope** and they are injected to other services or directives that have them as dependency.

### entryComponents (components)
registers components for offline compilation so that they can be used with ViewContainerRef.createComponent(). 
Components used in router configurations are added implicitly.

***

* **Modules** are imported 
* **Components** are declared
* **Services** are provided

![](https://i.imgur.com/pVJLvHr.png)


***
### example
```
// Angular
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';

// Components
import { AppComponent } from './app.component';
import { OfflineHeaderComponent } from './offline/offline-header/offline-header.component';
import { OnlineHeaderComponent } from './online/online-header/online-header.component';

// Services
import { RegisterService } from './services/register.service';

// Directives
import { ReCaptcha2Directive } from './directives/re-captcha2.directive';

@NgModule({
  declarations: [
    OfflineHeaderComponent,,
    OnlineHeaderComponent,
    ReCaptcha2Directive,
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
  ],
  providers: [
    RegisterService,
  ],
  entryComponents: [
    ChangePasswordComponent,
    TestamentComponent,
    FriendsListComponent,
    TravelConfirmComponent
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
***
### NgModule and scopes / visibility
* Title:	Understanding Angular modules (NgModule) and their scopes
  * Url:	https://medium.com/@cyrilletuzi/understanding-angular-modules-ngmodule-and-their-scopes-81e4ed6f7407

The confusion starts with components and services not having the same scope / visibility:

* declarations / components are in local scope (private visibility),
* providers / services are (generally) in global scope (public visibility).

It means the **components you declared are only usable in the current module**. If you need to use them outside, in other modules, you’ll have to **export** them:

![](https://i.imgur.com/Rd7E6aX.png)

Because given the difference of scope between components and services:

* if the module is imported for components, you’ll need to import it in each module needing them,
* if the module is imported for services, you’ll need to import it only once, in the first app module.
***

