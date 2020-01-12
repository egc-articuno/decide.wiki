# Welcome to angular booth

I am going to explain the implementation of an Angular project for begginners based on Decide, a django project as backend via DRF. This is my first try using Angular, any feedback will be welcomed.

* Contact: josperdom1@alum.us.es

## What is Angular ?

![](https://anthoncode.com/wp-content/uploads/2019/01/angular-logo-png.png)

Basically is the 'golden kid' Javascript framework, based on Type-Script ( A super-set of js) recently developed by microsoft. Angular is trend on 2020 without no doubt, one mastered could be the most powerful web page generator. It is focus on single page applications, and has full integration with VSCode.

## Why Angular ?

* MVC done right
* A declarative user interface
* Data models
* Behavior
* with directives
* Flexibility with filters
* Write less code
* DOM manipulations where they belong
* Service providers where they belong
* Context aware communication
* Unit testing ready

## Main classes and components

#### **data.service.ts**

This class contains all the communication to the backend via http request.

`baseurl = 'http://127.0.0.1:8000/';`

  `getVotings(): Observable<Voting[]> {`

​    `return this.http.get<Voting[]>(this.baseurl + 'voting');`

  `}`

And global variables shared by different components such as tokens.

`private tokenSource = new BehaviorSubject<string>('Not ready token');`

`currentToken = this.tokenSource.asObservable();`

`changeToken(token: string) {`

​    `this.tokenSource.next(token);`

  `}`

#### **voting.model.ts**

Here, we declare the model of all entities we are going to work with. That way we automatize de Json deserializing matching the json body to the attributes of our new entity.

`export class Voting {`

​    `id: number;`

​    `name: string;`

​    `desc: string;`

​    `question: Question;`

​    `start_date: Date;`

​    `end_date: Date;`

​    `pub_key: PubKey;`

​    `auths: Auth[];`

​    `tally: any;`

​    `postproc: any;`

`}`

#### **login component**

Advanced form based on `FormsModule`

#### **voting-list component**

Simple listing using `*ngFor`

#### **voting-form component**

#### **model.spec.ts**

We have the test of our models, run with `ng serve` . Angular testing is based on Jasmine and Karma.

  `it('should create an instance of User', () => {`

​    `expect(new User()).toBeTruthy();`

  `});`

## Run it !

After install all dependencies required for Angular, you can run this project having the Decide server running (taking in account the `baseurl` on  dataservice.ts) via `ng serve`.

WARNING: You have to allow CORS on your browser ( I am using an extension in Chrome)

## Bibliography

https://angular.io/tutorial

https://codingpotions.com/angular-testing

https://medium.com/@luukgruijs/understanding-creating-and-subscribing-to-observables-in-angular-426dbf0b04a3

