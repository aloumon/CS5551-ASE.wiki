# LAb 3 Nutrition App
Application to detect food energetic value
## Team Lab Details:
1. Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE
2. Claude Aloumon https://github.com/aloumon/CS5551-ASE
# Requirements:
 The objective of this lab is consist on the fact that the app should have a login and register pages that would help the user to access the food analyzer tool. This lab should use the following API link:
  * https://api.nutritionix.com/v1_1/search
  * https://responsivevoice.org/api/
# Workflow

App Files
 Our application is based on those following angular files. Those files control its functionality .

### Index.html
This is the beginning  point HTML file. The app component is injected where the line occurs.  The required files from external sources are downloaded in this file.






`<!DOCTYPE html>`
`<html>`
`<head>`
    `<base href="/" />`
    `<title>Nutrition App</title>`
    `<meta name="viewport" content="width=device-width, initial-scale=1" />`

    `<!-- bootstrap css -->`
    `<link href="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.3.1/css/bootstrap.min.css" rel="stylesheet" />`
    `<!-- Text-to-Speech js file -->`
    `<script src="https://code.responsivevoice.org/responsivevoice.js?key=4VtmQIHH"></script>`
    `<!-- JQuery js file -->`
    `<script src="https://code.jquery.com/jquery-2.1.4.min.js"></script>`
`</head>`
`<body>`
    `<app>Loading...</app>`
`</body>`
`</html>`

### app.module.ts
This file route and control all of the different components, libraries and other files together into a functional application.

`import { NgModule } from '@angular/core';`
`import { BrowserModule } from '@angular/platform-browser';`
`import { ReactiveFormsModule } from '@angular/forms';`
`import { HttpClientModule, HTTP_INTERCEPTORS } from '@angular/common/http';`

`// used to create fake backend`
`import { fakeBackendProvider } from './_helpers';`

`import { appRoutingModule } from './app.routing';`
`import { JwtInterceptor, ErrorInterceptor } from './_helpers';`
`import { AppComponent } from './app.component';`
`import { HomeComponent } from './home';`
`import { LoginComponent } from './login';`
`import { RegisterComponent } from './register';`

`@NgModule({`
    `imports: [`
        `BrowserModule,`
        `ReactiveFormsModule,`
        `HttpClientModule,`
        `appRoutingModule`
    `],`
    `declarations: [`
        `AppComponent,`
        `HomeComponent,`
        `LoginComponent,`
        `RegisterComponent`
    `],`
    `providers: [`
        `{ provide: HTTP_INTERCEPTORS, useClass: JwtInterceptor, multi: true },`
        `{ provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },`

        `// provider used to create fake backend`
        `fakeBackendProvider`
    `],`
    `bootstrap: [AppComponent]`
`})`
`export class AppModule { };`

### app.routing.ts

By routing between each component,it holds the routing procedures for the project. 

`import { Routes, RouterModule } from '@angular/router';`
`import { HomeComponent } from './home';`
`import { LoginComponent } from './login';`
`import { RegisterComponent } from './register';`
`import { AuthGuard } from './_helpers';`

`const routes: Routes = [`
    `{ path: '', component: HomeComponent, canActivate: [AuthGuard] },`
    `{ path: 'login', component: LoginComponent },`
    `{ path: 'register', component: RegisterComponent },`

    `// otherwise redirect to home`
    `{ path: '**', redirectTo: '' }`
`];`

`export const appRoutingModule = RouterModule.forRoot(routes);`

### app.component.html
This file help to display the navigation bar at the top of the application and  the shared area of the application.

`<!-- nav -->`
`<nav class="navbar navbar-expand navbar-dark bg-dark" *ngIf="currentUser">`
    `<div class="navbar-nav">`
        `<a class="nav-item nav-link" routerLink="/">Home</a>`
        `<a class="nav-item nav-link" (click)="logout()">Logout</a>`
    `</div>`
`</nav>`

`<!-- main content container -->`
`<div class="container">`
    `<div class="row pt-4">`
        `<div class="col-sm-8 offset-sm-2">`
            `<router-outlet></router-outlet>`
        `</div>`
    `</div>`
`</div>`
### app.component.ts
Maintain the routing process of a user between the home page and login.

`import { Component } from '@angular/core';`
`import { Router } from '@angular/router';`

`import { AuthenticationService } from './_services';`

`@Component({ selector: 'app', templateUrl: 'app.component.html' })`
`export class AppComponent {`
    `currentUser: any;`

    `constructor(`
        `private router: Router,`
        `private authenticationService: AuthenticationService`
    `) {`
        `this.authenticationService.currentUser.subscribe(x => this.currentUser = x);`
    `}`

    `logout() {`
        `this.authenticationService.logout();`
        `this.router.navigate(['/login']);`
    `}`
`}`
### authentication.service.ts
 The user logins and logoffs with the fake back-end database are controlled through this file.

`import { Injectable } from '@angular/core';`
`import { HttpClient } from '@angular/common/http';`
`import { BehaviorSubject, Observable } from 'rxjs';`
`import { map } from 'rxjs/operators';`

`@Injectable({ providedIn: 'root' })`
`export class AuthenticationService {`
    `private currentUserSubject: BehaviorSubject<any>;`
    `public currentUser: Observable<any>;`

    `constructor(private http: HttpClient) {`
        `this.currentUserSubject = new BehaviorSubject<any>(JSON.parse(localStorage.getItem('currentUser')));`
        `this.currentUser = this.currentUserSubject.asObservable();`
    `}`

    `public get currentUserValue() {`
        `return this.currentUserSubject.value;`
    `}`

    `login(username, password) {`
        `return this.http.post<any>(`${config.apiUrl}/users/authenticate`, { username, password })`
            `.pipe(map(user => {`
                `// store user details and jwt token in local storage to keep user logged in between page refreshes`
                `localStorage.setItem('currentUser', JSON.stringify(user));`
                `this.currentUserSubject.next(user);`
                `return user;`
            `}));`
    `}`

    `logout() {`
        `// remove user from local storage and set current user to null`
        `localStorage.removeItem('currentUser');`
        `this.currentUserSubject.next(null);`
    `}`
`}`
### user.service.ts
Components, through this service, add, remove and retrieve users.

`import { Injectable } from '@angular/core';`
`import { HttpClient } from '@angular/common/http';`

`@Injectable({ providedIn: 'root' })`
`export class UserService {`
    `constructor(private http: HttpClient) { }`

    `getAll() {`
        `return this.http.get<any[]>(`${config.apiUrl}/users`);`
    `}`

    `register(user) {`
        `return this.http.post(`${config.apiUrl}/users/register`, user);`
    `}`

    `delete(id) {`
        `return this.http.delete(`${config.apiUrl}/users/${id}`);`
    `}`
`}`
### auth.guard.ts
 In the case the user is successfully logged in,he is directed to the home page thanks to this file.

`import { Injectable } from '@angular/core';`
`import { Router, CanActivate, ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';`

`import { AuthenticationService } from '../_services';`

`@Injectable({ providedIn: 'root' })`
`export class AuthGuard implements CanActivate {`
    `constructor(`
        `private router: Router,`
        `private authenticationService: AuthenticationService`
    `) {}`

    `canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot) {`
        `const currentUser = this.authenticationService.currentUserValue;`
        `if (currentUser) {`
            `// authorised so return true`
            `return true;`
        `}`

        `// not logged in so redirect to login page with the return url`
        `this.router.navigate(['/login'], { queryParams: { returnUrl: state.url }});`
        `return false;`
    `}`
`}`
### fake-backend.ts
This file role is  maintaining the fake back-end database and exposing the rules of interaction  with the database.

`import { Injectable } from '@angular/core';`
`import { HttpRequest, HttpResponse, HttpHandler, HttpEvent, HttpInterceptor, HTTP_INTERCEPTORS } from '@angular/common/http';`
`import { Observable, of, throwError } from 'rxjs';`
`import { delay, mergeMap, materialize, dematerialize } from 'rxjs/operators';`

`// array in local storage for registered users`
`let users = JSON.parse(localStorage.getItem('users')) || [];`

`@Injectable()`
`export class FakeBackendInterceptor implements HttpInterceptor {`
    `intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {`
        `const { url, method, headers, body } = request;`

        `// wrap in delayed observable to simulate server api call`
        `return of(null)`
            `.pipe(mergeMap(handleRoute))`
            `.pipe(materialize()) // call materialize and dematerialize to ensure delay even if an error is thrown (https://github.com/Reactive-Extensions/RxJS/issues/648)`
            `.pipe(delay(500))`
            `.pipe(dematerialize());`

        `function handleRoute() {`
            `switch (true) {`
                `case url.endsWith('/users/authenticate') && method === 'POST':`
                    `return authenticate();`
                `case url.endsWith('/users/register') && method === 'POST':`
                    `return register();`
                `default:`
                    `// pass through any requests not handled above`
                    `return next.handle(request);`
            `}`
        `}`

        `// route functions`

        `function authenticate() {`
            `const { username, password } = body;`
            `const user = users.find(x => x.username === username && x.password === password);`
            `if (!user) return error('Username or password is incorrect');`
            `return ok({`
                `id: user.id,`
                `username: user.username,`
                `firstName: user.firstName,`
                `lastName: user.lastName,`
                `token: 'fake-jwt-token'`
            `})`
        `}`

        `function register() {`
            `const user = body`

            `if (users.find(x => x.username === user.username)) {`
                `return error('Username "' + user.username + '" is already taken')`
            `}`

            `user.id = users.length ? Math.max(...users.map(x => x.id)) + 1 : 1;`
            `users.push(user);`
            `localStorage.setItem('users', JSON.stringify(users));`

            `return ok();`
        `}`

        `// helper functions`

        `function ok(body?) {`
            `return of(new HttpResponse({ status: 200, body }))`
        `}`

        `function error(message) {`
            `return throwError({ error: { message } });`
        `}`
    `}`
`}`

`export const fakeBackendProvider = {`
    `// use fake backend in place of Http service for backend-less development`
    `provide: HTTP_INTERCEPTORS,`
    `useClass: FakeBackendInterceptor,`
    `multi: true`
`};`
### jwt.interceptor.ts
In the UI, the http request routing and login tokens are controlled through this file.

`import { Injectable } from '@angular/core';`
`import { HttpRequest, HttpHandler, HttpEvent, HttpInterceptor } from '@angular/common/http';`
`import { Observable } from 'rxjs';`

`import { AuthenticationService } from '../_services';`

`@Injectable()`
`export class JwtInterceptor implements HttpInterceptor {`
    `constructor(private authenticationService: AuthenticationService) {}`

    `intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {`
        `if(request.url.startsWith('https://api.nutritionix.com') ||`
            `request.url.startsWith('https://responsivevoice.org')) {`
            `return next.handle(request);`
        `}`

        `// add authorization header with jwt token if available`
        `let currentUser = this.authenticationService.currentUserValue;`
        `if (currentUser && currentUser.token) {`
            `request = request.clone({`
                `setHeaders: {`
                    `Authorization: `Bearer ${currentUser.token}``
                `}`
            `});`
        `}`

        `return next.handle(request);`
    `}`
`}`
### error.interceptor.ts
Usually, with this file, if the API sends a 401, the app logs off and throws an error message.
 
`import { Injectable } from '@angular/core';`
`import { HttpRequest, HttpHandler, HttpEvent, HttpInterceptor } from '@angular/common/http';`
`import { Observable, throwError } from 'rxjs';`
`import { catchError } from 'rxjs/operators';`

`import { AuthenticationService } from '../_services';`

`@Injectable()`
`export class ErrorInterceptor implements HttpInterceptor {`
    `constructor(private authenticationService: AuthenticationService) {}`

    `intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {`
        `return next.handle(request).pipe(catchError(err => {`
            `if (err.status === 401) {`
                `// auto logout if 401 response returned from api`
                `this.authenticationService.logout();`
                `location.reload(true);`
            `}`
            
            `const error = err.error.message || err.statusText;`
            `return throwError(error);`
        `}))`
    `}`
`}`

### Login Page
 As advised by the instructor not to stand from the scratch, our researches were based on the Angular 7 - User Registration and Login Example & Tutorial of Jason Watmore.

Login Page
![image](https://user-images.githubusercontent.com/60244009/74603573-69d4b000-507a-11ea-9dae-b9bf20d0d7b6.png)

login.component.html
WE can observe the display of the login form through the following coding file.

`<div *ngIf="error" class="alert alert-danger">{{error}}</div>`
`<div *ngIf="success" class="alert alert-success">{{success}}</div>`
`<h2>Login</h2>`
`<form [formGroup]="loginForm" (ngSubmit)="onSubmit()">`
    `<div class="form-group">`
        `<label for="username">Username</label>`
        `<input type="text" formControlName="username" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.username.errors }" />`
        `<div *ngIf="submitted && f.username.errors" class="invalid-feedback">`
            `<div *ngIf="f.username.errors.required">Username is required</div>`
        `</div>`
    `</div>`
    `<div class="form-group">`
        `<label for="password">Password</label>`
        `<input type="password" formControlName="password" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.password.errors }" />`
        `<div *ngIf="submitted && f.password.errors" class="invalid-feedback">`
            `<div *ngIf="f.password.errors.required">Password is required</div>`
        `</div>`
    `</div>`
    `<div class="form-group">`
        `<button [disabled]="loading" class="btn btn-primary">`
            `<span *ngIf="loading" class="spinner-border spinner-border-sm mr-1"></span>`
            `Login`
        `</button>`
        `<a routerLink="/register" class="btn btn-link">Register</a>`
    `</div>`
`</form>`
`login.component.ts`
`This file handles the functions of the login form.`

`import { Component, OnInit } from '@angular/core';`
`import { Router, ActivatedRoute } from '@angular/router';`
`import { FormBuilder, FormGroup, Validators } from '@angular/forms';`
`import { first } from 'rxjs/operators';`

`import { AuthenticationService } from '../_services'`

`@Component({ templateUrl: 'login.component.html' })`
`export class LoginComponent implements OnInit {`
    `loginForm: FormGroup;`
    `loading = false;`
    `submitted = false;`
    `returnUrl: string;`
    `error: string;`
    `success: string`

    `constructor(`
        `private formBuilder: FormBuilder,`
        `private route: ActivatedRoute,`
        `private router: Router,`
        `private authenticationService: AuthenticationService`
    `) {`
        `// redirect to home if already logged in`
        `if (this.authenticationService.currentUserValue) {`
            `this.router.navigate(['/']);`
        `}`
    `}`

    `ngOnInit() {`
        `this.loginForm = this.formBuilder.group({`
            `username: ['', Validators.required],`
            `password: ['', Validators.required]`
        `});`

        `// get return url from route parameters or default to '/'`
        `this.returnUrl = this.route.snapshot.queryParams['returnUrl'] || '/';`

        `// show success message on registration`
        `if (this.route.snapshot.queryParams['registered']) {`
            `this.success = 'Registration successful';`
        `}`
    `}`

    `// convenience getter for easy access to form fields`
    `get f() { return this.loginForm.controls; }`

    `onSubmit() {`
        `this.submitted = true;`

        `// reset alerts on submit`
        `this.error = null;`
        `this.success = null;`

        `// stop here if form is invalid`
        `if (this.loginForm.invalid) {`
            `return;`
        `}`

        `this.loading = true;`
        `this.authenticationService.login(this.f.username.value, this.f.password.value)`
            `.pipe(first())`
            `.subscribe(`
                `data => {`
                    `this.router.navigate([this.returnUrl]);`
                `},`
                `error => {`
                    `this.error = error;`
                    `this.loading = false;`
                `});`
    `}`
`}`
### Registration Page
AS for any regular registration form, this component is the standpoint for any User having the first contact with the tool. 

Registration Page
![image](https://user-images.githubusercontent.com/60244009/74603637-3ba3a000-507b-11ea-9260-f00df7b8668b.png)



### register.component.html
 The code file behind the registration form is revealed as follow.

`<div *ngIf="error" class="alert alert-danger">{{error}}</div>`
`<h2>Register</h2>`
`<form [formGroup]="registerForm" (ngSubmit)="onSubmit()">`
    `<div class="form-group">`
        `<label for="firstName">First Name</label>`
        `<input type="text" formControlName="firstName" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.firstName.errors }" />`
        `<div *ngIf="submitted && f.firstName.errors" class="invalid-feedback">`
            `<div *ngIf="f.firstName.errors.required">First Name is required</div>`
        `</div>`
    `</div>`
    `<div class="form-group">`
        `<label for="lastName">Last Name</label>`
        `<input type="text" formControlName="lastName" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.lastName.errors }" />`
        `<div *ngIf="submitted && f.lastName.errors" class="invalid-feedback">`
            `<div *ngIf="f.lastName.errors.required">Last Name is required</div>`
        `</div>`
    `</div>`
    `<div class="form-group">`
        `<label for="username">Username</label>`
        `<input type="text" formControlName="username" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.username.errors }" />`
        `<div *ngIf="submitted && f.username.errors" class="invalid-feedback">`
            `<div *ngIf="f.username.errors.required">Username is required</div>`
        `</div>`
    `</div>`
    `<div class="form-group">`
        `<label for="password">Password</label>`
        `<input type="password" formControlName="password" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.password.errors }" />`
        `<div *ngIf="submitted && f.password.errors" class="invalid-feedback">`
            `<div *ngIf="f.password.errors.required">Password is required</div>`
            `<div *ngIf="f.password.errors.minlength">Password must be at least 6 characters</div>`
        `</div>`
    `</div>`
    `<div class="form-group">`
        `<button [disabled]="loading" class="btn btn-primary">`
            `<span *ngIf="loading" class="spinner-border spinner-border-sm mr-1"></span>`
            `Register`
        `</button>`
        `<a routerLink="/login" class="btn btn-link">Cancel</a>`
    `</div>`
`</form>`
### register.component.ts
This angular typical  file initializes the registration web form by controlling the form submission.

`import { Component, OnInit } from '@angular/core';`
`import { Router } from '@angular/router';`
`import { FormBuilder, FormGroup, Validators } from '@angular/forms';`
`import { first } from 'rxjs/operators';`

`import { UserService, AuthenticationService } from '../_services';`

`@Component({ templateUrl: 'register.component.html' })`
`export class RegisterComponent implements OnInit {`
    `registerForm: FormGroup;`
    `loading = false;`
    `submitted = false;`
    `error: string;`

    `constructor(`
        `private formBuilder: FormBuilder,`
        `private router: Router,`
        `private authenticationService: AuthenticationService,`
        `private userService: UserService`
    `) {`
        `// redirect to home if already logged in`
        `if (this.authenticationService.currentUserValue) {`
            `this.router.navigate(['/']);`
        `}`
    `}`

    `ngOnInit() {`
        `this.registerForm = this.formBuilder.group({`
            `firstName: ['', Validators.required],`
            `lastName: ['', Validators.required],`
            `username: ['', Validators.required],`
            `password: ['', [Validators.required, Validators.minLength(6)]]`
        `});`
    `}`

    `// convenience getter for easy access to form fields`
    `get f() { return this.registerForm.controls; }`

    `onSubmit() {`
        `this.submitted = true;`

        `// stop here if form is invalid`
        `if (this.registerForm.invalid) {`
            `return;`
        `}`

        `this.loading = true;`
        `this.userService.register(this.registerForm.value)`
            `.pipe(first())`
            `.subscribe(`
                `data => {`
                    `this.router.navigate(['/login'], { queryParams: { registered: true }});`
                `},`
                `error => {`
                    `this.error = error;`
                    `this.loading = false;`
                `});`
    `}`
`}`
### Main Page
The User access this page when the login is successfully proceeded. It contains the link to the nutrition and voice recognition  API mentioned above. Here, the name of the meal to be analyzed is said or typed into a text area to research its energetic contents.   

The coding system is build as follow.

`<p>Please enter the name of a food item to retrieve the amount of calories contained in a serving and its weight:</p>`
`<form [formGroup]="foodForm" (ngSubmit)="onSubmit()">`
    `<div class="form-group">`
        `<label for="FoodItem">Food Item</label>`
        `<input type="text" id="FoodItem" formControlName="FoodItem" class="form-control">`
    `</div>`
    `<div class="form-group">`
        `<button onclick="responsiveVoice.speak($('#FoodItem').val());" class="btn btn-primary">`
            `Search`
        `</button>`
    `</div>`
`</form>`
The following displays the nutritional info when it is received.

`<div *ngIf="item">`
    `<p>Food: {{item.name}}</p>`
    `<p>Calories per serving: {{item.calories}}</p>`
    `<p>Weight per serving in grams: {{item.weight}}</p>`
`</div>`
`The following code initializes the web form to get user input and the onSubmit function to handle when a user wants to search for a food item.`

`import { Component, OnInit } from '@angular/core';`
`import { HttpClient } from '@angular/common/http';`
`import { FormBuilder, FormGroup, Validators } from '@angular/forms';`

`@Component({ templateUrl: 'home.component.html' })`
`export class HomeComponent implements OnInit {`
    `foodForm: FormGroup;`
    `item;`

    `constructor(`
        `private http: HttpClient,`
        `private formBuilder: FormBuilder`
    `) { }`
    
    `ngOnInit() {`
        `this.foodForm = this.formBuilder.group({`
            `FoodItem: ['', Validators.required]`
        `});`
    `}`

    `onSubmit() {`
        `const base = 'https://api.nutritionix.com/v1_1/search/';`
        `const food = this.foodForm.controls.FoodItem.value + '?results=0:1&fields=*';`
        `const appID = '&appId=45876827';`
        `const apiKey = '&appKey=5e64cf8b4630c5929e1c40949be9290e';`
        `this.http.get(base + food + appID + apiKey)`
            `.subscribe((data: any) => this.item = {`
                `name: data.hits[0].fields.item_name,`
                `calories:  data.hits[0].fields.nf_calories,`
                `weight: data.hits[0].fields.nf_serving_weight_grams`
            `});`
    `}`
`}`
The following is the initial main page. Main Page
![image](https://user-images.githubusercontent.com/60244009/74603702-0186ce00-507c-11ea-8ebc-fdf886f05f5f.png)


The following is the main page with nutritional info of a food item displayed. Nutritional Info
![image](https://user-images.githubusercontent.com/60244009/74603916-4f9cd100-507e-11ea-8699-c535a6bd744a.png)
# Youtube video
[click here](https://youtu.be/K8Z0OFGMPcY) 
