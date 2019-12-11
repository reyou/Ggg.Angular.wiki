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
### Title:	javascript - How can I `await` on an Rx Observable? - Stack Overflow
  * Url:	https://stackoverflow.com/questions/34190375/how-can-i-await-on-an-rx-observable


### Using a Custom Equality Checker (distinctUntilChanged)
![](https://i.imgur.com/nxu6eJo.png)

### Taking and Skipping Events (skipWhile and takeWhile)
![](https://i.imgur.com/orJRXDY.png)