# Repository Templates

Typical repository layouts for a Java service on AWS, a React app on AWS, and an Angular app on AWS. Each side comment says why the item is needed and how the flow uses it.

## Java on AWS

A request enters through the load balancer, hits the Spring Boot container, runs business logic, then talks to the database or another AWS service.

```text
order-service/
├── pom.xml                          # why: lists Spring, AWS SDK, and DB libraries. flow: Maven reads this to compile and package the JAR
├── README.md                        # why: run, test, and deploy steps. flow: a new developer starts here
├── .gitignore                       # why: keeps build output and secrets out of Git. flow: Git skips these paths on commit
├── mvnw                             # why: same Maven version on every machine. flow: ./mvnw package builds without a local Maven install
├── mvnw.cmd                         # why: Windows entry for the same wrapper. flow: mvnw.cmd package on Windows
├── Dockerfile                       # why: packages the JAR as a container. flow: CI builds the image and pushes it to ECR
├── docker-compose.yml               # why: local Postgres and LocalStack. flow: start these, then start the app against them
├── src/
│   ├── main/
│   │   ├── java/com/example/order/
│   │   │   ├── OrderServiceApplication.java  # why: starts Spring. flow: JVM runs this, then Spring creates every bean
│   │   │   ├── controller/          # why: HTTP entry. flow: ALB request -> controller -> service
│   │   │   ├── service/             # why: business rules and transactions. flow: controller -> service -> repository or client
│   │   │   ├── repository/          # why: database access. flow: service -> repository -> RDS
│   │   │   ├── model/               # why: table mapping. flow: repository reads and writes these entities
│   │   │   ├── dto/                 # why: API request and response shape. flow: controller accepts DTOs and returns DTOs
│   │   │   ├── client/              # why: AWS SDK calls. flow: service -> client -> S3, SQS, or SNS
│   │   │   ├── config/              # why: security, AWS beans, CORS. flow: runs before controllers and applies to every request
│   │   │   └── exception/           # why: one error format. flow: any failure becomes a consistent HTTP response
│   │   └── resources/
│   │       ├── application.yml      # why: shared settings. flow: Spring loads this at startup
│   │       ├── application-dev.yml  # why: local and dev values. flow: dev profile overrides the shared file
│   │       ├── application-prod.yml # why: AWS endpoints and secrets. flow: prod profile reads env vars or Secrets Manager
│   │       └── db/migration/        # why: schema changes. flow: Flyway runs these before the app serves traffic
│   └── test/java/com/example/order/ # why: prove behavior before deploy. flow: CI runs these; a failure stops the pipeline
├── infra/
│   ├── main.tf                      # why: creates VPC, ECS/EKS, RDS, IAM, queues. flow: pipeline applies this before deploying the image
│   ├── variables.tf                 # why: inputs such as region and size. flow: environment files fill these values
│   ├── outputs.tf                   # why: URLs, ARNs, endpoints. flow: later steps and apps read these after apply
│   └── environments/
│       ├── dev.tfvars               # why: dev names and sizes. flow: terraform apply -var-file=dev.tfvars
│       └── prod.tfvars              # why: prod names and sizes. flow: terraform apply -var-file=prod.tfvars
├── .github/workflows/deploy.yml     # why: repeatable release. flow: test -> build image -> push ECR -> deploy ECS/EKS
└── docs/                            # why: architecture and runbooks. flow: used during review, incidents, and handover
```

Request flow: client → ALB → controller → service → repository/RDS or client/AWS → response.

## React on AWS

The browser loads static files from CloudFront. React then calls the backend API and, when needed, Cognito for login.

```text
my-react-app/
├── package.json                     # why: scripts and dependencies. flow: npm install, then npm run build
├── package-lock.json                # why: same package versions everywhere. flow: CI installs exactly these versions
├── README.md                        # why: local run and AWS deploy steps. flow: a new developer starts here
├── .gitignore                       # why: keeps node_modules, dist, and .env out of Git. flow: Git skips these on commit
├── .env.example                     # why: lists required variables without secrets. flow: copy to .env before local run
├── .env.production                  # why: production API URL. flow: build bakes this URL into the JS bundle
├── vite.config.js                   # why: dev server and production build. flow: npm run build writes dist/ for S3
├── index.html                       # why: page shell. flow: CloudFront returns this first, then the browser loads JS
├── public/
│   ├── favicon.ico                  # why: browser tab icon. flow: copied into dist/ unchanged
│   └── assets/                      # why: static images and fonts. flow: served as-is from S3/CloudFront
├── src/
│   ├── main.jsx                     # why: starts React. flow: browser runs this after index.html loads
│   ├── App.jsx                      # why: root component. flow: main.jsx renders App, App renders routes
│   ├── routes/AppRoutes.jsx         # why: maps URLs to pages. flow: navigation -> matching page
│   ├── pages/
│   │   ├── HomePage.jsx             # why: main screen. flow: route opens this page, page calls services
│   │   └── LoginPage.jsx            # why: sign-in screen. flow: user submits credentials -> Cognito -> token stored
│   ├── components/
│   │   ├── common/                  # why: buttons, inputs, modals. flow: pages reuse these; they do not call AWS
│   │   └── layout/                  # why: header, sidebar, footer. flow: wraps pages after login
│   ├── features/                    # why: one folder per business area in larger apps. flow: route -> feature page -> feature service
│   ├── hooks/                       # why: reusable UI logic. flow: pages call hooks for data and form state
│   ├── services/
│   │   ├── apiClient.js             # why: backend HTTP. flow: page -> apiClient -> API Gateway/ALB -> Java service
│   │   └── authService.js           # why: Cognito login and tokens. flow: login -> Cognito -> token -> apiClient sends it
│   ├── store/                       # why: shared client state. flow: pages read and update session, user, and cached data
│   ├── utils/                       # why: helpers and formatters. flow: pages and services call these for dates, money, validation
│   ├── styles/                      # why: global CSS. flow: loaded once when the app starts
│   └── assets/                      # why: images used by components. flow: bundled into dist/ at build time
├── infra/
│   ├── main.tf                      # why: S3, CloudFront, Route 53, Cognito. flow: pipeline applies this to host the site
│   └── environments/                # why: dev and prod names. flow: terraform apply uses the matching tfvars
└── .github/workflows/deploy.yml     # why: publish the UI. flow: build dist/ -> upload S3 -> invalidate CloudFront
```

Request flow: user → CloudFront → S3 → React page → Cognito if login is needed → API → Java service on AWS.

## Angular on AWS

Angular uses the same hosting model as React. CloudFront serves the built app, then Angular calls the API with a Cognito token.

```text
my-angular-app/
├── package.json                     # why: scripts and dependencies. flow: npm install, then ng build
├── package-lock.json                # why: same package versions everywhere. flow: CI installs exactly these versions
├── angular.json                     # why: build, serve, and test config. flow: ng build reads this and writes dist/
├── tsconfig.json                    # why: TypeScript compiler options. flow: ng build and ng test both use this
├── tsconfig.app.json                # why: app-only compiler settings. flow: production build uses this file
├── tsconfig.spec.json               # why: test-only compiler settings. flow: ng test uses this file
├── README.md                        # why: local run and AWS deploy steps. flow: a new developer starts here
├── .gitignore                       # why: keeps node_modules, dist, and cache out of Git. flow: Git skips these on commit
├── src/
│   ├── main.ts                      # why: starts Angular. flow: browser loads this after index.html
│   ├── index.html                   # why: page shell. flow: CloudFront returns this first, then Angular boots
│   ├── styles.scss                  # why: global styles. flow: applied to every page at startup
│   ├── environments/
│   │   ├── environment.ts           # why: local API URL. flow: ng serve uses this file
│   │   └── environment.prod.ts      # why: AWS API URL and Cognito IDs. flow: ng build --configuration production bakes these in
│   ├── assets/                      # why: images, icons, static files. flow: copied into dist/ and served from S3
│   └── app/
│       ├── app.component.ts         # why: root component class. flow: bootstrap creates this first
│       ├── app.component.html       # why: root template. flow: renders the router outlet for the current page
│       ├── app.component.scss       # why: root styles. flow: styles only the root shell
│       ├── app.config.ts            # why: router, HTTP, interceptors. flow: bootstrap reads this before any page loads
│       ├── app.routes.ts            # why: top-level URL mapping. flow: navigation -> guard -> feature page
│       ├── core/
│       │   ├── guards/              # why: protect pages. flow: route change -> guard checks session -> allow or send to login
│       │   ├── interceptors/        # why: auth header and error handling. flow: every HTTP call passes here and gets the Cognito token
│       │   └── services/
│       │       ├── auth.service.ts  # why: Cognito login and session. flow: login -> Cognito -> token -> guards and interceptor use it
│       │       └── api.service.ts   # why: backend HTTP. flow: feature -> api service -> interceptor -> API Gateway/ALB -> Java service
│       ├── shared/
│       │   ├── components/          # why: reusable UI. flow: feature pages import these widgets
│       │   ├── pipes/               # why: display formatting. flow: templates use these for dates, currency, text
│       │   └── directives/          # why: shared DOM behavior. flow: templates attach these to elements
│       ├── features/
│       │   └── orders/
│       │       ├── orders.routes.ts # why: feature URLs. flow: app.routes loads this when the user opens orders
│       │       ├── pages/           # why: feature screens. flow: route opens a page, page calls the feature service
│       │       ├── components/      # why: UI used only by this feature. flow: pages compose these
│       │       └── services/        # why: orders API calls. flow: page -> orders service -> api service -> backend
│       └── models/                  # why: TypeScript interfaces. flow: services and pages share these shapes
├── infra/
│   ├── main.tf                      # why: S3, CloudFront, Cognito, DNS. flow: pipeline applies this to host the site
│   └── environments/                # why: dev and prod names. flow: terraform apply uses the matching tfvars
├── .github/workflows/deploy.yml     # why: publish the UI. flow: ng build -> upload S3 -> invalidate CloudFront
└── e2e/                             # why: browser tests of the real flow. flow: CI opens the app and checks login and pages
```

Request flow: user → CloudFront → Angular route → guard → page → interceptor adds Cognito token → API → Java service on AWS.
