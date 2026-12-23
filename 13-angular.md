# Angular

62 questions. Each answer is one or two technical points.

### Components and directives

- **What is an Angular directive, and what are the three kinds?**

  - A directive adds behavior to HTML. A component is a directive with its own template.
  - A structural directive adds or removes DOM, such as `*ngIf` and `*ngFor`. An attribute directive changes an existing element, such as `ngClass` or `ngStyle`.

- **How is a component different from a directive?**

  - A component owns a template and is used as a tag, like `<app-claim>`.
  - A directive has no template. It is applied as an attribute on an element that already exists.

- **How do you write a custom attribute directive?**

  - I generate the directive, inject `ElementRef` to reach the host element, and listen with `@HostListener` for something like `mouseenter`.
  - The template puts the selector on the element as an attribute.

- **How does a parent component pass data to a child, and how does the child notify the parent?**

  - The parent binds a value with `@Input`. The child emits with `@Output` and an `EventEmitter`.
  - Components that are not parent and child share a service instead of threading events across the tree.

### Services, modules, and routing

- **Why do you put logic in a service instead of the component?**

  - API calls and rules that more than one screen needs do not belong in the component.
  - A service is injected wherever it is needed, and `providedIn: 'root'` makes that one shared instance.

- **How does Angular decide which injector creates a service?**

  - It checks the component injector, then the module, then the root.
  - A service provided on the component gets a new instance per component, which is what I want for a wizard that must not leak its state. `providedIn: 'root'` is the app-wide singleton.

- **What does an NgModule contain, and why split a feature out of `AppModule`?**

  - It declares the components, directives, and pipes it owns, imports what they need, provides module-level services, and exports what other modules may use.
  - A feature module is what the router lazy-loads, so that area is not in the first download. Newer apps often skip the module and lazy-load a standalone component the same way.

- **How does Angular routing show a different screen without a full reload?**

  - Each route maps a path to a component, and `<router-outlet>` is where the match is rendered. A path like `user/:id` supplies the id.
  - A `CanActivate` guard runs before navigation and sends an anonymous user to login.

- **How do you attach an Authorization header to every API call without repeating it in each service?**

  - An interceptor implements `intercept`, clones the request, and sets the bearer token on the clone. The original request is immutable.
  - I register the interceptor with `multi: true` so it runs alongside the others.

### Forms, change detection, and RxJS

- **What are the four kinds of data binding?**

  - Interpolation (`{{ }}`) writes text. Property binding (`[ ]`) sets a DOM property. Event binding (`( )`) calls a method on a user action.
  - Two-way binding (`[(ngModel)]`) keeps a form field and the component in sync.

- **How is Angular's two-way binding different from React's data flow?**

  - `ngModel` updates the model and the input together, which is convenient for forms.
  - React state flows down, and an `onChange` handler writes the new value back, so the source of the change is always the event.

- **When do you use reactive forms instead of template-driven forms?**

  - I use reactive forms whenever the form is validated, built dynamically, or unit tested, because the `FormGroup` lives in the class.
  - Template-driven forms are only for a small form whose logic fits in the template.

- **Why does Angular use RxJS?**

  - HTTP, route parameters, and form value changes all arrive as streams.
  - Operators such as `switchMap` and `takeUntil` let me compose those streams and cancel the previous HTTP call when the input changes.

- **How do you keep a large Angular app from re-rendering everything?**

  - Feature areas are lazy-loaded. `ChangeDetectionStrategy.OnPush` checks a component only when an input reference changes.
  - `trackBy` on `*ngFor` reuses rows, and the `async` pipe subscribes and unsubscribes so a forgotten subscription does not leak.

### TypeScript and security

- **Why is the Angular app written in TypeScript rather than JavaScript?**

  - TypeScript is JavaScript with compile-time types. Mismatched models and missing fields fail the build instead of failing in the browser.
  - That is what makes a large component and service layer safe to change.

- **How does Angular stop a bound string from becoming an XSS bug?**

  - Bindings are sanitized, so a `<script>` in a value is rendered as text.
  - I call `DomSanitizer.bypassSecurityTrustHtml` only for HTML this app produced, never for HTML a user typed.

### Angular questions that were not covered yet

- **What is Angular, and what does the framework include?**

  - Angular is a TypeScript framework for single-page apps.
  - It includes components, dependency injection, routing, forms, and `HttpClient`, so a project does not assemble those from separate libraries.

- **What is a component in Angular?**

  - A component is a class with a template, styles, and a selector. The class holds the state and the methods the template calls.
  - The router or a parent template creates it.

- **What is dependency injection in Angular?**

  - A class declares what it needs in the constructor, and Angular supplies it from an injector. The component does not construct its services.
  - That makes the service replaceable in a test.

- **What is a pipe, and what is the difference between a pure and an impure pipe?**

  - A pipe transforms a value in the template, such as `date` or `currency`.
  - A pure pipe reruns only when its input reference changes. An impure pipe reruns on every change-detection cycle, so I avoid it unless the input is mutated in place.

- **What are Angular lifecycle hooks?**

  - `ngOnInit` runs after the first inputs are set, which is where I start a load. `ngOnChanges` runs when an input changes.
  - `ngOnDestroy` unsubscribes and clears timers. `ngAfterViewInit` runs after the view exists.

- **How do you call an API with `HttpClient`?**

  - I inject `HttpClient` and call `get` or `post`. It returns an Observable. The component uses the `async` pipe or subscribes.
  - An interceptor adds the auth header. Errors are handled with `catchError`.

- **What is lazy loading in Angular?**

  - A route loads a feature only when the user opens it, with `loadChildren` or `loadComponent`. The first download stays smaller.
  - A guard can still block that route.

- **What is a route guard?**

  - A guard runs before navigation. `CanActivate` allows the route or redirects to login.
  - `CanDeactivate` can stop leaving a form with unsaved changes.

- **What is change detection, and what does `OnPush` change?**

  - Change detection checks components and updates the DOM when bindings change. The default strategy checks on every event.
  - `OnPush` checks a component when an input reference changes, an event fires inside it, or an async pipe emits.

- **What is NgRx?**

  - NgRx is Redux for Angular. A component dispatches an action, an effect calls the API, and a reducer writes the new state.
  - I use it when many screens share one workflow. A service with a signal or a `BehaviorSubject` is enough for a smaller app.

- **How do you test an Angular component?**

  - `TestBed` creates the component with fake services. I set inputs, trigger the template, and assert on the rendered text.
  - `HttpTestingController` checks the request and returns a stub response.

- **What is the `async` pipe?**

  - The `async` pipe subscribes to an Observable or a Promise and renders the latest value.
  - It unsubscribes when the component is destroyed, which is safer than a manual subscribe in the class.

### AngularJS

- **What is AngularJS, and how is it different from Angular?**

  - AngularJS is the 1.x framework, written in JavaScript and built around `$scope` and controllers.
  - Angular, from version 2 on, is a different framework built on components and TypeScript. New work uses Angular, not AngularJS.

- **What is two-way data binding in AngularJS?**

  - `ng-model` keeps the input and the scope property in sync. A change in the view updates the model, and a change in the model updates the view.
  - Angular replaced that default with one-way binding plus an explicit event.

- **What is the digest cycle?**

  - AngularJS runs a digest after an event it knows about. It checks every watcher and updates the DOM when a value changed.
  - Work outside AngularJS, such as a raw `setTimeout`, needs `$apply` before the view updates.

- **What is `$scope` in AngularJS?**

  - `$scope` is the object the controller and the view share. Child scopes inherit from parent scopes.
  - A primitive on a child scope can hide the parent value, which is why `controllerAs` and an object on the scope were the safer pattern.

- **What is the difference between a service and a factory in AngularJS?**

  - A factory returns the object the injector will share. A service is constructed with `new` and the injector shares that instance. Both are singletons.
  - A factory is the flexible one when the returned value is not a class instance.

- **How does `$http` work in AngularJS?**

  - `$http` sends an HTTP request and returns a promise. `.then` receives the response.
  - An interceptor can add a header or handle a 401 for every call. Angular replaced `$http` with `HttpClient`.

- **How do you share data between controllers in AngularJS?**

  - I do not put shared data on `$rootScope`. A service holds the data, and both controllers inject that service.
  - Events with `$emit` and `$broadcast` are for notifications, not for the data itself.

- **What is an isolated scope in an AngularJS directive?**

  - An isolated scope stops the directive from inheriting the parent scope.
  - `@` passes a string, `=` passes a two-way binding, and `&` passes an expression the directive can call. That is how a reusable directive gets its inputs.

### More Angular questions

- **What is `ViewEncapsulation` in Angular?**

  - By default Angular scopes component styles so they do not leak out. `None` turns that off and the styles become global.
  - I leave the default unless a shared theme must style a child.

- **What is `ActivatedRoute`, and how do you read a route parameter?**

  - `ActivatedRoute` is the current route. `paramMap` emits the path parameters, such as the claim id.
  - I subscribe or use a signal from the route, and I do not parse the URL by hand.

- **What is a route resolver?**

  - A resolver loads data before the route activates. The component receives the data already loaded. I use it when the screen should not render empty.
  - A slow resolver delays the navigation, so I keep it to the data the page cannot open without.

- **What is `FormArray`, and how do you add a control at runtime?**

  - `FormArray` is a list of controls inside a reactive form. `push` adds a row and `removeAt` drops one.
  - I use it for a repeating section, such as several phone numbers.

- **How do you write a custom validator?**

  - A validator is a function that returns `null` when the value is valid, or an error object when it is not. I attach it to the control.
  - An async validator calls the API, such as checking that an email is free.

- **What is a Zone in Angular?**

  - Zone.js patches async APIs such as `setTimeout` and click handlers. When that work finishes, Angular runs change detection.
  - Code that runs outside the zone does not trigger a check until I re-enter it.

- **What is the difference between AOT and JIT compilation?**

  - JIT compiles templates in the browser. AOT compiles them at build time, so the browser downloads less compiler code and template errors fail the build.
  - Production builds use AOT.

- **How do you create a custom pipe?**

  - I write a class with `@Pipe` and a `transform` method, then use it in the template as `value | myPipe`.
  - I keep it pure unless the input is mutated in place.

- **What are actions, reducers, and effects in NgRx?**

  - An action describes what happened. A reducer returns the next state.
  - An effect listens for an action, calls the API, and dispatches a success or failure action. The reducer does not call HTTP.

- **What is the difference between Jasmine and Karma?**

  - Jasmine is the test framework: `describe`, `it`, and `expect`. Karma is the runner that launches the browser and executes those tests.
  - A current Angular project may use Jest instead of Karma.

- **How do you add a second language to an Angular app?**

  - I mark the strings for extraction, generate a translation file per locale, and build or serve that locale. Dates and currency use the locale pipes.
  - I do not concatenate translated fragments into a sentence.

- **What does the Angular CLI do?**

  - `ng new` creates the project. `ng generate` adds a component, service, or guard. `ng serve` runs the dev server, and `ng build` produces the production files.
  - `ng update` moves the app to a newer Angular version.

- **How do you use environment configuration in Angular?**

  - Build-time values live in environment files or `fileReplacements`.
  - Runtime values, such as the API URL for each cluster, I load from a JSON file or inject at deploy time so one build can move between environments.

- **What is a `Subject` in RxJS, and when do you use one in Angular?**

  - A `Subject` is an Observable you can also push values into. A `BehaviorSubject` also remembers the latest value, which is how a service shares the current user.
  - I expose it as an Observable so callers cannot call `next`.

- **How do you authenticate in an Angular app?**

  - The login call returns a token or sets a cookie. A guard blocks private routes, and an interceptor attaches the token.
  - The API still checks every request. Hiding a button is not authorization.

### More AngularJS questions

- **What does `ng-app` do?**

  - `ng-app` marks the root of the AngularJS application and names the module to bootstrap.
  - Without it, or without `angular.bootstrap`, the directives on the page do nothing.

- **What is a controller in AngularJS?**

  - A controller sets up `$scope` for a view: the data and the methods the template calls.
  - It is not the place for HTTP or shared rules. Those belong in a service.

- **What are the compile and link phases of a directive?**

  - Compile walks the template once and prepares it. Link runs for each instance and binds the scope to the DOM.
  - DOM listeners belong in link, and I remove them when the scope is destroyed.

- **How do you avoid minification bugs in AngularJS dependency injection?**

  - Minification renames function parameters, and AngularJS injects by parameter name.
  - I use the array form, `['$http', function ($http) { ... }]`, or `ng-annotate`, so the names survive minification.

- **What is the difference between `ngRoute` and `ui-router`?**

  - `ngRoute` maps a URL to one template and controller. `ui-router` uses states and can nest views. Large AngularJS apps usually used `ui-router`.
  - Angular replaced both with its router.

- **What is a filter in AngularJS?**

  - A filter formats a value in an expression, such as `{{ amount | currency }}`. I can write a custom filter.
  - Angular pipes are the same idea.

- **How does `ng-repeat` work, and why use `track by`?**

  - `ng-repeat` stamps the template once per item. Without `track by`, AngularJS matches items by identity and rebuilds DOM when the array is replaced.
  - `track by item.id` reuses the row.

- **What is the difference between `$http` and `$resource`?**

  - `$http` is the raw HTTP service and returns a promise. `$resource` wraps a REST URL with `get`, `save`, and `query`.
  - I use `$http` when the API is not a simple resource.

- **What do `ng-dirty`, `ng-pristine`, `ng-touched`, and `ng-valid` mean?**

  - Pristine means the user has not changed the field. Dirty means they have. Touched means the field lost focus. Valid means the current validators pass.
  - I show an error after dirty or touched, not on first paint.

- **What is the difference between `$emit`, `$broadcast`, and `$on`?**

  - `$emit` sends an event up the scope chain. `$broadcast` sends it down. `$on` listens.
  - I use a service for shared data, and events only for a notification.

- **What is transclusion in AngularJS?**

  - Transclusion inserts the markup from inside the directive tag into the directive template. `ng-transclude` is the insertion point.
  - It is how a panel directive wraps content the caller supplies.

## System flow

```mermaid
flowchart LR
  subgraph request [Request]
    cli[CLI build] --> browser[Browser]
    browser --> boot[Bootstrap]
    boot --> injector[Injector]
    browser --> router[Router]
    router --> guard[Route guard]
    guard --> resolver[Resolver]
    resolver --> component[Component]
    component --> service[Service]
    injector --> service
    service --> interceptor[HTTP interceptor]
    interceptor --> http[HttpClient]
    http --> api[Backend API]
  end
  subgraph response [Response]
    api --> http
    http --> interceptor
    interceptor --> service
    service --> component
    component --> template[Template]
    template --> bind[Binding, directive, pipe]
    bind --> detect[Change detection]
    detect --> browser
  end
  subgraph side [Side paths]
    component --> child[Child input and output]
    child --> component
    component --> forms[Reactive form]
    component --> rxjs[RxJS]
    component --> ngrx[NgRx store]
    ngrx --> component
    ngapp[AngularJS ng-app] --> scope[Controller and scope]
    scope --> digest[Digest cycle]
    digest --> httpjs[$http]
    httpjs --> scope
  end
```
