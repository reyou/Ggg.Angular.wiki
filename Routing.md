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

