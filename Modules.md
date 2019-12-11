### intro
This is like C# namespaces. `NgModule` is a way to `organize your dependencies` for 
1. the compiler and 
2. dependency injection.

### Modules hierarchy
* Title:	Avoiding common confusions with modules in Angular - Angular In Depth
  * Url:	https://blog.angularindepth.com/avoiding-common-confusions-with-modules-in-angular-ada070e6891f

The biggest confusion regarding imported modules is that developers think they make a hierarchy. And it’s probably reasonable to assume that a module that imports other modules becomes the parent module for its imports. **However, that’s not what happens**. **All modules are merged during compilation phase**. And thus **there’s no hierarchical relationship between the module** that is imported and the module that imports.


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

![](https://i.imgur.com/IxfCAtq.png)

makes the **exported declarations** of other modules **available in the current module**.
Angular's `@NgModule()` `imports` and TypeScript `import` are entirely different concepts.

### declarations (components, directives, pipes)

![](https://i.imgur.com/lMMWubJ.png)

“declarations” is for things you’ll use in your **templates**: mainly **components** (~ views: the classes displaying data), but also directives and pipes.

are to make directives (including components and pipes) from the current module **available** to other directives **in the current module**. Selectors of **directives, components or pipes** are only matched against the HTML if they are declared or imported. **Everything inside declarations knows each other**. 

For example following is a custom component, can be used in another component.
```
<intro1-search-user-textbox advanced="false"></intro1-search-user-textbox>
```

### exports 
makes the **components, directives, and pipes** **available** in modules **that add this module to imports**. exports can also be used to re-export modules such as CommonModule and FormsModule, which is often done in shared modules.

**Understanding the Exports**: For a module that contains directives and pipes intended for use elsewhere in the application, **the exports property is the most important** in the `@NgModule` decorator because it defines the set of directives, components, and pipes that the module provides for use when it is imported elsewhere in the application. The exports property can contain individual classes and module types, although both must already be listed in the declarations or imports property. When the module is imported, the types listed behave as though they had been added to the importing module’s declarations property.

![](https://i.imgur.com/x3WXSuf.png)

### providers (services)
“providers” is for **services** (~ models: the classes getting and handling data). 
Since **Angular 6**, services don’t need to be registered in a module anymore. The use of “providers” in a `NgModule` is now limited to overriding existing services.

Providers are to **make services and values known to DI** (dependency injection). They are added to the **root scope** and they are injected to other services or directives that have them as dependency.

#### basic
![](https://i.imgur.com/YQ6Ef2I.png)

#### injection token 
![](https://i.imgur.com/DPkr6K7.png)

#### Resolving a Dependency with Multiple Objects
![](https://i.imgur.com/83bCljX.png)

### Using InjectionToken with Subject and Observable
![](https://i.imgur.com/KgfKPqt.png)

#### Using the Value Provider
![](https://i.imgur.com/ktOjwrq.png)

#### Using the Factory Provider
![](https://i.imgur.com/SlIU8zL.png)

### Using Factory (useFactory) with dependencies (deps)
![](https://i.imgur.com/koqkqrV.png)
![](https://i.imgur.com/GArFmyK.png)

#### Using the Existing Service Provider
![](https://i.imgur.com/cqozw7a.png)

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

### example
* Title:	Introduction to NgModules – Components, Dependency Injection, and Testing « ng-book.com – blog
  * Url:	https://blog.ng-book.com/introduction-to-ngmodules-components-dependency-injection-and-testing/

```
@Component({
  selector: 'hello-world',
  template: `<div>Hello world</div>`
})
class HelloWorld {
}
```
We want the compiler to know that the following HTML should use our hello-world component (and that hello-world isn't some random invalid tag):

```
<div>
  <hello-world></hello-world>
</div>
```

```
// app.ts
 
@NgModule({
  imports: [ BrowserModule ],
  declarations: [ HelloWorld ],
  bootstrap: [ HelloWorld ]
})
class HelloWorldAppModule {}
 
platformBrowserDynamic().bootstrapModule(HelloWorldAppModule);
```

We want to use the HelloWorld component in this app. Here's a key thing to keep in mind: **Every component must be declared in some NgModule.** Here we put `HelloWorld` into the declarations of this `NgModule`.

We say the HelloWorld component belongs to the HelloWorldAppModule - **every component can belong to only one `NgModule`**.

You'll often **group multiple components together into one NgModule**, much like you might use a **namespace** in a language like Java.

#### Component Visibility

In order to use any component, the current `NgModule` **has to know about it**. For instance, say we wanted to use a user-greeting component in our hello-world component like this:

```
 <!-- hello-world template -->
  <div>
    <user-greeting></user-greeting> 
    world
  </div>
```

For any **component to use another component** **it must be accessible via the `NgModule` system**. There are two ways to make this happen:

1. Either the user-greeting component is **part of the same NgModule** (e.g. HelloWorldAppModule) or
1. The **HelloWorldAppModule imports the module** that the UserGreeting component is in.
Let's say we want to go the second route. Here's the implementation of our UserGreeting component along with the UserGreetingModule:

```
@Component({
  selector: 'user-greeting',
  template: `<span>hello</span>`
})
class UserGreeting {
}
 
@NgModule({
  declarations: [ UserGreeting ],
  exports: [ UserGreeting ] // Think of exports as the list of public components for this NgModule.
})
export class UserGreetingModule {}
 
```

Notice here that we added a new key: exports. Think of exports as the list of public components for this NgModule. The implication here is that you can easily have **private components by simply not listing them in exports**.

If you forget to put your component in both declarations and exports (and then try to use it in another module via imports) **it won't work**. In order to use a component in another module via imports you must put your component in both places (declarations - for private, exports - for public to outside).

Now we can use this in our HelloWorld component by importing it into the HelloWorldAppModule like so:

```
// updated HelloWorldAppModule
 
@NgModule({
  declarations: [ HelloWorld ], // private
  imports: [ BrowserModule, UserGreetingModule ], // <-- added
  bootstrap: [ HelloWorld ], 
})
class HelloWorldAppModule {}
```


