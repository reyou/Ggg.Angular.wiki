### intro
* Observable => Producer
* Observer => Subscriber
* Map => Transformer
```
let observable = Rx.Observable.create((observer: any) => {
  observer.next(`Hey guys!`);
});

let observable2 = Rx.Observable.create((observer: any) => {
  observer.next(`How is it going?`);
});

let newObs = merge(observable, observable2);

newObs.subscribe((x: any) => {
  addItem(x);
});
```
