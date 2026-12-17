# Angular

16 questions. Each answer is what you would say out loud.

### Components and directives

- What is an Angular directive, and what are the three kinds?

  A directive adds behavior to HTML. A component is a directive with its own template, a structural directive adds or removes DOM such as `*ngIf` and `*ngFor`, and an attribute directive changes an existing element such as `ngClass` or `ngStyle`.

- How is a component different from a directive?

  A component owns a template and is used as a tag, like `<app-claim>`. A directive has no template and is applied as an attribute on an element that already exists.

- How do you write a custom attribute directive?

  I generate the directive, inject `ElementRef` to reach the host element, and listen with `@HostListener` for something like `mouseenter`. The template puts the selector on the element as an attribute.

- How does a parent component pass data to a child, and how does the child notify the parent?

  The parent binds a value with `@Input`. The child emits with `@Output` and an `EventEmitter`. Components that are not parent and child share a service instead of threading events across the tree.

### Services, modules, and routing

- Why do you put logic in a service instead of the component?

  API calls and rules that more than one screen needs do not belong in the component. A service is injected wherever it is needed, and `providedIn: 'root'` makes that one shared instance.

- How does Angular decide which injector creates a service?

  It checks the component injector, then the module, then the root. A service provided on the component gets a new instance per component, which is what I want for a wizard that must not leak its state. `providedIn: 'root'` is the app-wide singleton.

- What does an NgModule contain, and why split a feature out of `AppModule`?

  It declares the components, directives, and pipes it owns, imports what they need, provides module-level services, and exports what other modules may use. A feature module is what the router lazy-loads, so that area is not in the first download. Newer apps often skip the module and lazy-load a standalone component the same way.

- How does Angular routing show a different screen without a full reload?

  Each route maps a path to a component, and `<router-outlet>` is where the match is rendered. A path like `user/:id` supplies the id. A `CanActivate` guard runs before navigation and sends an anonymous user to login.

- How do you attach an Authorization header to every API call without repeating it in each service?

  An interceptor implements `intercept`, clones the request, and sets the bearer token on the clone. The original request is immutable. I register the interceptor with `multi: true` so it runs alongside the others.

### Forms, change detection, and RxJS

- What are the four kinds of data binding?

  Interpolation (`{{ }}`) writes text. Property binding (`[ ]`) sets a DOM property. Event binding (`( )`) calls a method on a user action. Two-way binding (`[(ngModel)]`) keeps a form field and the component in sync.

- How is Angular's two-way binding different from React's data flow?

  `ngModel` updates the model and the input together, which is convenient for forms. React state flows down, and an `onChange` handler writes the new value back, so the source of the change is always the event.

- When do you use reactive forms instead of template-driven forms?

  I use reactive forms whenever the form is validated, built dynamically, or unit tested, because the `FormGroup` lives in the class. Template-driven forms are only for a small form whose logic fits in the template.

- Why does Angular use RxJS?

  HTTP, route parameters, and form value changes all arrive as streams. Operators such as `switchMap` and `takeUntil` let me compose those streams and cancel the previous HTTP call when the input changes.

- How do you keep a large Angular app from re-rendering everything?

  Feature areas are lazy-loaded. `ChangeDetectionStrategy.OnPush` checks a component only when an input reference changes. `trackBy` on `*ngFor` reuses rows, and the `async` pipe subscribes and unsubscribes so a forgotten subscription does not leak.

### TypeScript and security

- Why is the Angular app written in TypeScript rather than JavaScript?

  TypeScript is JavaScript with compile-time types. Mismatched models and missing fields fail the build instead of failing in the browser, which is what makes a large component and service layer safe to change.

- How does Angular stop a bound string from becoming an XSS bug?

  Bindings are sanitized, so a `<script>` in a value is rendered as text. I call `DomSanitizer.bypassSecurityTrustHtml` only for HTML this app produced, never for HTML a user typed.
