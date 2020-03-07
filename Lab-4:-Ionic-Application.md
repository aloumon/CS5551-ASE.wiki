 # Lab 4 Ionic Application

# Simple Ionic Application

### Team Lab Details:

Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE

Claude Aloumon https://github.com/aloumon/CS5551-ASE

### Requirements:

Create a simple ionic application using any of the ionic templates
_ [tabs, sidemenu] and Make changes to the template to display

1. Login and Registration Activities.
The application must have a sign up and login activities.

2. A Main page.
The Page should be Mashup of at least Two Web Services.
One of them should be from the list of knowledge/Machine learning/AI services.

3. Testing.
Write at least 3-unit test cases related to your application.
Deploy the application to android device/ web/ ionic lab.

## Workflow:

install ionic lab.
create app with ionic lab.
Login and Registration Activities.
create more pages with ionic lab.
Redesign the Main page.
Testing the app login and pages.
Run the app and take screenshots.
Finally, created wiki report & and record YouTube video.

### Part 1: Login and Registration Activities.
### Login & Signup page

![image](https://user-images.githubusercontent.com/60244009/76137337-4d84bd00-6001-11ea-99a0-4ea34eb48604.png)

### login page

![image](https://user-images.githubusercontent.com/60244009/76137318-039bd700-6001-11ea-9b6b-33414e657e90.png)




### Part 2: A Main page.

Empty home page (main page or tab 2)

![image](https://user-images.githubusercontent.com/60244009/76137371-d6035d80-6001-11ea-9898-436981b28007.png)

No Activities yet


### Part 3: Testing.

Look up for item

![image](https://user-images.githubusercontent.com/60244009/76137404-3abeb800-6002-11ea-82c7-a9429957e7fd.png)
Show more info in this item


### Implementation

In [ 2nd picture ] you will see the price from walmart lab & Google Cloud Vision using API.
The another price api we using for product, it will gives the product price info when you type some word of the product name.
In [ 3rd picture ]The another price api we using for product, it will gives the product price info when you type some word of the product name.

Now, the code for API request part
```javascript
 searchapiItems(apiItemsName) {
    var url = 'http://api.walmartlabs.com/v1/search?apiKey=vwtzj6yrpv53yrp62squshbm&lsPublisherId={Your%20LinkShare%20Publisher%20Id}&query='+encodeURI(apiItemsName);
    this.data = this.http.get(url).map(ite => (ite));
    var response = this.data;
    return response; }
```

For the testing part.

`import { async, TestBed } from "@angular/core/testing";`
`import { IonicModule, Platform } from "ionic-angular";`
`import { StatusBar } from "@ionic-native/status-bar";`
`import { SplashScreen } from "@ionic-native/splash-screen";`
`import { StatusBarMock, SplashScreenMock, PlatformMock } from "ionic-mocks-jest";`
`import { MyApp } from "./app.component";`
`import { Settings } from "../providers";`
`export class SettingsServiceStub{`
	`public get(key: any): any {`
		`Observable.of(key);	} }`
`describe("MyApp Component", () => {`
  `let fixture;`
  `let component;`
  `beforeEach(`
    `async(() => {`
      `TestBed.configureTestingModule({`
        `declarations: [MyApp],`
        `imports: [IonicModule.forRoot(MyApp),     ],`
        `providers: [`
          `{ provide: StatusBar,  useFactory: () => StatusBarMock.instance() },`
          `{ provide: SplashScreen,  useFactory: () => SplashScreenMock.instance() },`
          `{ provide: Platform, useFactory: () => PlatformMock.instance() },`
          `{ provide: Settings, useClass: SettingsServiceStub }    ]   });  })  );`
  `beforeEach(() => {`
    `fixture = TestBed.createComponent(MyApp);`
    `component = fixture.componentInstance;  });`
  `it("should be created", () => {`
    `expect(component instanceof MyApp).toBe(true);  });`
  `it("should have 14 pages", () => {`
    `expect(component.pages.length).toBe(14);  });`
  `it("root should be tutorial", () => {`
`//console.log(component);`
  `expect(component.rootPage).toBe('TutorialPage');  }); });`

### For video check this link below :

[Click link](https://www.youtube.com/watch?v=aef6q140QEw&feature=youtu.be)


### All Codes & Files in this link below :

[Click link](https://github.com/aloumon/CS5551-ASE)

### Conclusion:

In conclusion, we were able to do Lab 4 after we failed many times. However, with some help we did it finally .Also, we learn how to use API and with ionic in WebStorm app.