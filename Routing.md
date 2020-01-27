### RouterModule

(alias) class RouterModule  
import RouterModule  
@usageNotes — RouterModule can be imported multiple times: once per lazily-loaded bundle. 
Since the router deals with a global shared resource--location, **we cannot have more than one router service active**.
That is why there are two ways to create the module: `RouterModule.forRoot` and `RouterModule.forChild`.

1. forRoot creates a module that contains all the directives, the given routes, and the router service itself.
1. forChild creates a module that contains all the directives and the given routes, but does not include the router service.

![](https://lh5.googleusercontent.com/JRdzyHknlBnuGBGlW7C-qKZDubfTyfcPwqx_YWsWvdj2nex1lPs47uyB9dJ4zswx6DCsUhEYM7OvpKWJHWlqxMft1RJtRvD2eGxHDN0y6dl-EVHuFXgutwRvCrYVUQygPMjsFfo)

### ActivatedRoute

(alias) class ActivatedRoute  
import ActivatedRoute  
Provides access to information about a route associated with a component that is loaded in an outlet. Use to traverse the `RouterState` tree and extract information from nodes.
```
{@example router/activated-route/module.ts region="activated-route" header="activated-route.component.ts"}
@publicApi
```


### example

**\SportsStore\src\app\app.module.ts**
```
import { BrowserModule } from "@angular/platform-browser";
import { NgModule } from "@angular/core";
import { StoreModule } from "./store/store.module";
import { AppComponent } from "./app.component";
import { StoreComponent } from "./store/store.component";
import { CheckoutComponent } from "./store/checkout.component";
import { CartDetailComponent } from "./store/cartDetail.component";
import { RouterModule } from "@angular/router";

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    StoreModule,
    RouterModule.forRoot([
      { path: "store", component: StoreComponent },
      { path: "cart", component: CartDetailComponent },
      { path: "checkout", component: CheckoutComponent },
      { path: "**", redirectTo: "/store" }
    ])
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

**\SportsStore\src\app\app.component.ts**
```
import { Component } from "@angular/core";
@Component({
  selector: "app",
  template: "<router-outlet></router-outlet>"
})
export class AppComponent {}
```

**\SportsStore\src\app\store\store.component.ts**
```
import { Router } from "@angular/router";
```
```
export class StoreComponent {
  public selectedCategory = null;
  public productsPerPage = 4;
  public selectedPage = 1;
  constructor(
    private repository: ProductRepository,
    private cart: Cart,
    private router: Router
  ) {}
```
```
  addProductToCart(product: Product) {
    this.cart.addLine(product);
    this.router.navigateByUrl("/cart");
  }
```

**\SportsStore\src\app\store\store.module.ts**
```
import { RouterModule } from "@angular/router";
```
```
@NgModule({
  imports: [ModelModule, BrowserModule, FormsModule, RouterModule],
  declarations: [
    StoreComponent,
    CounterDirective,
    CartSummaryComponent,
    CartDetailComponent,
    CheckoutComponent
  ],
  exports: [StoreComponent, CartDetailComponent, CheckoutComponent]
})
export class StoreModule {}

```

**\SportsStore\src\app\store\cartSummary.component.html**
```
<button
    class="btn btn-sm bg-dark text-white"
    [disabled]="cart.itemCount == 0"
    routerLink="/cart"
  >
```

***
**\SportsStore\src\app\admin\admin.module.ts**

```
import { RouterModule } from "@angular/router";
import { AuthComponent } from "./auth.component";
import { AdminComponent } from "./admin.component";
/* The RouterModule.forChild method is used to define the 
routing configuration for the feature module, which is then included 
in the module’s imports property. */
let routing = RouterModule.forChild([
  { path: "auth", component: AuthComponent },
  {
    path: "main",
    component: AdminComponent,
    canActivate: [AuthGuard],
    children: [
      { path: "products/:mode/:id", component: ProductEditorComponent },
      { path: "products/:mode", component: ProductEditorComponent },
      { path: "products", component: ProductTableComponent },
      { path: "orders", component: OrderTableComponent },
      { path: "**", redirectTo: "products" }
    ]
  },
  { path: "main", component: AdminComponent, canActivate: [AuthGuard] },
  { path: "**", redirectTo: "auth" }
]);
```

***
### Example
* Title:	Angular 8 - JWT Authentication Example & Tutorial | Jason Watmore's Blog
  * Url:	https://jasonwatmore.com/post/2019/06/22/angular-8-jwt-authentication-example-tutorial

**\angular-8-jwt-authentication-example\src\app\app.module.ts**
![](https://i.imgur.com/7i2on3d.png)

**\angular-8-jwt-authentication-example\src\app\app.routing.ts**
![](https://i.imgur.com/ttyqYsw.png)

#### Routes and ChildRoutes
![](https://lh5.googleusercontent.com/qJXbgUKg0IzdAtq4XcOGXRbOUA-uUi26khs3D8ipitTF4h7_FdYSYvHorEiz_M9S7zd6X4QDCnYnmKHMlbdaJArn6r3CwKTTH0M1pFI)

#### Router
![](https://lh4.googleusercontent.com/oimS1QOjtjROWrV6uZyi01UZD-cybWsueEuiC4B8s4OhkdsMOTSao04DG8D5mt_oiwgiZaki8eVSzMfcfXAvC_I6-Sjbhpv1lNAUIcavJ7hgpZe1LHJZeFQ1qq2mJBj7FBCbVOw)

#### RouterLink, RouterLinkActive and RouterLinkActiveOptions
![](https://lh5.googleusercontent.com/T6EyeaxSYuj6i8AR1VzwnUXagGnFWWAqTQ_Q1FgT-sjKw6zEUDhC6ZThbF7hSvBGJpUV9Dc-AxdEerukeJHaViB53scjUpB75s_swpp8EC-fH1Uu4kZpEcgZcd7a8V_D6-Msuj4) 

#### Applying the Resolver
![](https://lh3.googleusercontent.com/FpVtVe9GhgeVaroUvfKqm_8FTZF3GKOdQ7eYrs8VisNbqTRdIhjvDnbj8zWTLbwyaeVVLN36oNQZ-PSjUMTgHerDiE2GOTuGyu142ZE)

#### CanActivate
![](https://lh6.googleusercontent.com/gRUqrGdeFNIol3s1M6mHG8dIz95OUNdHQrPDbMOBKTDjrfug-cUXuOBHpjCSJvQYeDpFUHAADUr1qHzd1ZPTKJpsEGM7FzYA_udIdJb-fVx-aJLpNjGSeYZKl_dPcW2idBPf4as)

#### TermsGuard
![](https://lh4.googleusercontent.com/GcM2jrOLc1pPmPpH6oYNFL0tnS8RUf294_5n5U35RbS2Mq4Sq9hhhYHvBmIRqtJqkVVigGr3V-nhuPD4inPxtguBt5VptYS0aiSVGIA)

#### CanDeactivate Guard
![](https://lh3.googleusercontent.com/xJPD7f99zwdslcoisfio4wmbr39W5OxzR9HvNOt5rpMGraRMUDa0LezoD7xoIQ7fjFijMIdQHY11Cj0sfLo0WCzpCltp6c1EEK5N4BCEuxyt-xWOUkpidEDVPV5ftbHEyoQAesA)

#### Registration of the Guard
![](https://lh3.googleusercontent.com/v2hWomEAdX33JSRUBo5YvXOKkw3RSrv5ZL5Q-10x3X8we-vWEhbBfQNDAcPdNHUc4XSupVkQ5BdKjr5BY8ewdi2fhGENG7rNfBP29io)

## Dynamic Component Loading

#### Registering in the Route
![](https://lh6.googleusercontent.com/a0E8KHnESXfel2GGueQbB0aYwQNaYxyfwZc3Z72XekVKGsGUGkx7S8aJJLxOocUyJe5UKW5N3ETigWJ1W_TOpcOX0x3CbydmD3GYg-vZMUzgcn11Ow2HtfZF9FJqUA1wt7mhSFY)

#### Ondemand Module
![](https://lh3.googleusercontent.com/bdJ0BjlK-vQON37vTZtggsbTwkB7rcf273sqMqqjwvdXrk7GPzHOadZEO-n-f1CBazq6eK72g4XVpd5BNcK-H2FRGAFTa99chSt_AA)

![](https://lh5.googleusercontent.com/DiROnsyc6NIIOZTe5mY67W1JK0Qfce_f3SUB-om2IZeem-Gyw4hAp_baKtTdSY2k6Stv70ydAlF3oLwsrzTzjzw3Xm4nQPboP-4tYy8xeHib-aSjG5g27TET8bTHIFBERv7-1iw)

#### LoadGuard
![](https://lh6.googleusercontent.com/l76-hVPTO25K6s0oYZMuCf3pfnm-ZtuA1phKB5ntklhwsWBgS_ZHHHi4GnuFLJvS2l50x1SRTUk8IAqBM2YfHHwF4ThYyh1O_ONSRQCvBoQWP8IfPIJ-BAbXFijOPLct9haUqfk)

![](https://lh5.googleusercontent.com/yNFoD-lh70YPSM9kvJ_WGuGEiAKrOzels9xk7Ub4txHCvFFAfRJcu9G4ysWnSScSqt8MLSN2z6jH9komjhPcpgmYygCixUmbkS1vIg)

![](https://lh5.googleusercontent.com/6SM4m3t72KvVzr7hmCHn-0TGpv7gzrWV9uCLPMs7MpnukqEp2tKDD6rM-DJE7Y_PsGU0V_yzd-W0Plp8dS7iJ5ebhhKnnRFP8aL6UkEho9RPlLrSFibMiuax3Spwk7T7L1vl8cM)

![](https://lh4.googleusercontent.com/9ba8qvRVHDf1s1Fv6tlRWesWiAXVny59b06YhyEA7fvUpbsaS_3yN54gyb0M2IC5wHBG_1rV5-pvIub0iGEGArARpGyoNWiXMR_jZmIG1A2BFLgGVPZF8uPBuuosoBIi7gsnVfY)

![](https://lh4.googleusercontent.com/59mQGmM4c8eTd3GfoIxElt3ZVOiqD2byZv2mqqdP0Poujz3-7cSo9rAoCRnDc-0Wad_F4iNp6K8U3K1EmkzUkhSuwu34Li7SYtaiKwM_Pquhn-kUrC2v5Ly-4rtwSPxqcQ3_JyU)

### Targeting Named Outlets

#### Ondemand.component.html
![](https://lh6.googleusercontent.com/YywP85ndbEJd3yY8thOljwwy0gx0eeb8Ob1VgbbVw9KEepRnTQ8s0ZCbc-iitTpwMTRxmBhkZtwCfIIKGY3XMc8SPij_4_yXhwHKeKvNjq59DLoecPi9o7RZlyRKGOaLLV6jtBs)

#### Ondemand.module.ts
![](https://lh5.googleusercontent.com/EbL7Scostg3Kt8ej3HZFQYeLnvLxcAViAtK5CJ_IOp_VGFa6lcFgK5rmh1SmT-4dnN_R15-RWFltWhT2v1HT4YNhY2o1-A8nN1_Drc6omWCfmx1eiNgMFkgwvLJ-DSPdLOS3ZLQ)
