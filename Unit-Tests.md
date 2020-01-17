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

### appRef.tick()
The tick method starts the **Angular change detection process**, where Angular looks at the data in the
application and the expressions in the data binding and processes any changes. The data bindings in the
template use specific array indexes to display data, and now that an object has been removed from the
model, the bindings will be updated to display new values.

![](https://i.imgur.com/l6pFuja.png)
![](https://i.imgur.com/LkZdX4h.png)
![](https://i.imgur.com/e4AVXio.png)

***

### Unit Testing

* Title:	Overview • Angular
  * Url:	https://codecraft.tv/courses/angular/unit-testing/overview/

![](https://i.imgur.com/xUqraXB.jpg)

### Component injector test with Jasmine
* Title:	Angular Test Bed • Angular
  * Url:	https://codecraft.tv/courses/angular/unit-testing/angular-test-bed/

```
describe('User Settings Component', () => {
const httpClientMock = jasmine.createSpy('UserHttpClient');
const validationServiceMock = jasmine.createSpy('UserValidationService');

	beforeEach(() => {
		TestBed.configureTestingModule(
      {
        providers: [
          { provide: UserHttpClient, useValue: httpClientMock }
        ]
      }
    ).compileComponents();
    TestBed.overrideComponent(UserSettingsComponent, {
      set: {
        providers: [
          { provide: UserValidationService, useValue: validationServiceMock }
        ]
      }
    });

    fixture = TestBed.createComponent(UserSettingsComponent);
	const httpMock = fixture.debugElement.injector.get(UserHttpClient);
	httpMock.baseUrl = 'http://localhost:8000';
	component = fixture.componentInstance;
  	});

it('should get the user', async(()=> {
const validationMock = fixture.debugElement.injector.get(UserValidationService);
validationMock.validate = jasmine.createSpy("validate").and.returnValue(of(true));
// click button here
fixture.autoDetectChanges();
fixture.whenStable().then(() => {	
	expect(validationMock.validate).toHaveBeenCalledWith(
	user
	);
});
}))
}
```

### Title:	Jasmine unit testing: Don't forget to callThrough() — Federico Hatoum
  * Url:	https://hatoum.com/blog/2016/11/12/jasmine-unit-testing-dont-forget-to-callthrough

![](https://i.imgur.com/IOMcL2n.png)
![](https://i.imgur.com/0rG5Fgm.png)
![](https://i.imgur.com/GJUMaUR.png)

### Title:	angular - Testing error case with observables in services - Stack Overflow
  * Url:	https://stackoverflow.com/questions/39960146/testing-error-case-with-observables-in-services

![](https://i.imgur.com/5XmVX7u.png)

# Angular Unit Testing
![](https://lh3.googleusercontent.com/wdgFUYcrTt9uSFqp-2P9u60iptW3y09r9fOKiC6lx5KvM1ShtUmqQMDigWDYJwu57hQ-LjZs82QuNAOuLvZ_VaTDqL-TybfIO5kuXHrbrUmokgokZDUzf8d7cGL_oLFFDmJUqvA)

![](https://lh5.googleusercontent.com/bswhJoOfxK_ekh0irb0O7gfoQxemzhXV-0Eprp3vTuxsrObg2tU2ObLoJ7wNigTVFxEm4_04BjdH1ywkDb0UVFW17jk7HJBaDUnTvR99Nz4KzQYRF24t-AGUpxAM6iYzzCXlxJY)

### Useful Jasmine Methods
![](https://lh6.googleusercontent.com/V6Y1sOLnBSlaR0T2nhsEMoG9l-4gb62P7eIIcGc9N3k0oRQwainCLx8TN692GcR--ANxd352Wu0xq9Hx8nsyZQY3xnCMdxevS9GbJco)

### Useful Jasmine Evaluation Methods
![](https://lh6.googleusercontent.com/iQ0CTFfaFUxpAXBVnsoBqg7KZtfEOfO0YpIEtpdBpM-v-4d_rlFB5rFFJd9HWI-zwwMDKNDmTdomCIAUl_64nEOnbBN_ZhSbFPOtT8U)

### Useful TestBed Methods
![](https://lh6.googleusercontent.com/TQfiIk1mHW5kPmSrbtrdvhgx0Lv7iISVpSvz_9AJiL9JpcjD3xPRKRuxJDC4fnXTDDyK9EdYsqyIrp3jGr4d67KqYmWzh-VlTXkF-i1I0qat257yoBV8OsVNSLYuGMzZS4xd8cc)

### Useful ComponentFixture Methods and Properties
![](https://lh5.googleusercontent.com/GkdQC_6U4EuzaZj3C-YfZ4w3dKxSTc0mtWMC0KYl3dfMEg7vVOpb59zsJRmDxn2vWRA3VWoWpTgfxaCgjt0oDJuTzXHDEkO3KH9iqi8)

### Useful DebugElement Properties and Methods
![](https://lh5.googleusercontent.com/GJ72fyyHA657L8akw_5A1j3_EpsoMaOWO4DdnrULZZMoJJ1RgES7xDIcie_OvZM4RjJnwQsRWMjiqnE-XdIYZOx7VHGxDoKGD5VuIioyU6v_dT4upzHkLcfIVybHdtg1TKSiK5E)

### The By Methods
![](https://lh6.googleusercontent.com/Za0xzO1wnK5xvg54vTusM327lL_uMC_aeLMadZ60o94tDJdOKFdzEBLzuY3xOWE_TSh7l9EKoYBRRztOx4LrlCbF3ZV30vtxi6EgkCsJKAsL262N-_sIyQM7R5eHWJftDzY1GFY)

### Testing a Component with an External Template
![](https://lh4.googleusercontent.com/whAQ9DTvpB4kaSTJTzsni5HRcE8iZJP8I3GqRfG8LCDfadasGXGWWuHQl1J6Mm2kdystutENprA3cbHXxMD-OD8P5kjpBd3TWGeDWaYWBytYhK-f0nzHP88YavWETSez6SjuMVQ)

![](https://lh4.googleusercontent.com/7qxkFYZJhbI-3ZJNAo7ZAB0zQ4csF88LVW1fA-19ubqOKbRHhXk85E_R8_hGId5OnESYEEqo3IG1oIkczF84Xuky44431xH1i6IwTw)

![](https://lh3.googleusercontent.com/7p6ogeGSjTLOoeadlDVQHIQeRqe7Tn-82vGXyVW99UySFpCj7v46213U7hrszZSLTwveujMZIGWwzwQeRLwjRiBT1OeZhVPuPFgX1g-5bxwgEQ1kTC4FjC11kY2xJmQrHLu9KSk)

### Testing Output Properties
I could have invoked the component’s setHighlight method directly in the unit test, but instead I have chosen to trigger the mouseenter and mouseleave events, which will activate the output property indirectly. Before triggering the events, I use the subscribe method to receive the event from the output property, which is then used to check for the expected outcomes.

![](https://lh3.googleusercontent.com/pqzLLtKDIwYWheMtksx3MfZ5rIHD3_jzlesgtg1KJxJfdAxDQi5ztmxopRCpbA9oGwVm9g0vFe-Y_CCTxywf_U49C4TQl9AZ-wQsmz-lHEfG-fUGZvMJ6KyuxnciDjo6lrYu33Q)

![](https://lh3.googleusercontent.com/vI4afuVwyzMk6qVSGXodlcppUld6V6Bcfn-VH93KyrQd20Z9JzXEVsCFyqROAtB7ZQDoSJ2qf8JCmskJgrwdcYHYd5yaT2ar109NVBnsEbRXJQeJgJUC5GngS5JjbLwAb6nLi7A)

### Testing Input Properties

![](https://lh4.googleusercontent.com/9KnX3GZ8zF3Hxa7T86brXZ3v63mmFKUpJS50iR3nsj34quyAZy55HYKOlZNPDItsVdPFL6OhRg4JODoEvv29AjB1NNG7AicuRQpQx2h4hXJ2lbMX08f4XjQiOgG-jSdMFXQEB-4)

![](https://lh5.googleusercontent.com/D6VZyDAN5awxKquLk2aghbWWcRdCWbdbx61nLfAK0EZfl4Gi5JoWZsBEV8HTSndiTjisu23XTMey-HT4fUBba8M7600wI-Q189FAlCr2uAN1TWJvxuEdnYbLAxG954zSdj29Lsc)

![](https://lh6.googleusercontent.com/YxLMMSGjPEKBqcaHq6ATOeaH9Dwa8mD5lZvbpsqB6PLNcCkTkJIPhVPXkt9SriYt-RAyO3RM8TAMn7ajMA1-pV_k-mFaxcyAxobvY89zlTHnz0w5w3RMV9fmqjEz_oP0O2Y05CQ)

### Testing with Asynchronous Operations
![](https://lh4.googleusercontent.com/RS73DVTgBaqQGGBAhJ-lVHFeTlYYTvTH1AjyH_zfZB2sMgylEK3zntVRDKdjtJteVG7zhhn1QpR6DWtuuvdbyNXRLU_9wFQVVQK_Druk-4lt4lhMB0SFE19Fe1qGUcAil7l71gs)

![](https://lh4.googleusercontent.com/yaGVF2unLwvPXhOTyTLUCYPcZbdNdydv4w-QJQw6slHosX98_0g-HI-OUHQzoC22VGJERdFmv7X0TcvNz-2KF9pqgckHLjK4N-gHkOeoh5EqkwFjGRlLAvpuegvpfm8h-CkorlA)

### Testing an Angular Directive
1. Component
  2. HTMLElement
     3. Directive

![](https://lh6.googleusercontent.com/HfMBwwSxtdtNAb_qIWAq8ThSDDRSONQ-Ay0afCmbog7tUqEfiQWYG4tbMtp62xgHvxEhTxXhD7Es6LS0twuOnJ6v46tim7voWuidU704ah5h2TfqxOSByX0oRLMHRcYdSVW9rD0)

![](https://lh3.googleusercontent.com/WGuStwWGB07iClu-3j6yBZXxejzhiaO44J2ALVlGLwT7igzoow_a0OU1_2ueNwzHXSv9RYIaJlpcW1vJqqiOtEvKx_8lhVkviNGzQzlv_xY3oO373uW5PZRVhSFrqWfMu7yCr3s)
