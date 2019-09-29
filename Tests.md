### Angular - ng test
Url:	https://angular.io/cli/test

### command
```
$ ng test
$ ng test --code-coverage
```
### expect
```
expect(component.error.originalError).toEqual("server error"); // equal
expect(result).toBe(0); // number, integer
expect(greet(name)).toContain(name); // string
expect(cities).toContain("bengaluru"); // array
expect(component.error).not.toBeDefined(); // not
expect(component.error).toBeDefined(); // defined
expect(spy).toHaveBeenCalled(); // method called
expect(spy).toHaveBeenCalledWith(id) // method called with parameters
```

### before and after
```
  // runs before every test
  beforeEach(() => {
    // set up
    cityService = new CityService();
  });

  // runs after every test
  afterEach(() => {
    // tear down
    // perform clean up activity
  });
```

### spy
```
    // spyOn: utility method provided by Jasmine
    spyOn(service, "getProducts").and.callFake(() => {
      return Observable.from([products]);
    });
    // return
    spyOn(service, "getPersonList").and.returnValue(Observable.from([personList]));
```

### Observable
```
Observable.from([array]);
Observable.empty();
Observable.throw(error);
```

### TestBed
![](https://i.imgur.com/f9aDN1F.png)