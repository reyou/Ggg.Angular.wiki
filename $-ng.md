### $ ng

```
Available Commands:
  add Add support for a library to your project.
  new Creates a new directory and a new Angular app.
  generate Generates and/or modifies files based on a schematic.
  update Updates your application and its dependencies.
  build Builds your app and places it into the output path (dist/ by default).
  serve Builds and serves your app, rebuilding on file changes.
  test Run unit tests in existing project.
  e2e Run e2e tests in existing project.
  lint Lints code in existing project.
  xi18n Extracts i18n messages from source code.
  run Runs Architect targets.
  eject Temporarily disabled. Ejects your app and output the proper webpack configuration and scripts.
  config Get/set configuration values.
  help Help.
  version Outputs Angular CLI version.
  doc Opens the official Angular API documentation for a given keyword.
```

### $ ng version
```
Angular CLI: 6.0.8
Node: 10.14.1
OS: win32 x64
Angular: 6.1.10
... animations, common, compiler, compiler-cli, core, forms
... http, language-service, platform-browser
... platform-browser-dynamic, router

Package                           Version
-----------------------------------------------------------
@angular-devkit/architect         0.6.8
@angular-devkit/build-angular     0.6.8
@angular-devkit/build-optimizer   0.6.8
@angular-devkit/core              0.6.8
@angular-devkit/schematics        0.6.8
@angular/cli                      6.0.8
@ngtools/webpack                  6.0.8
@schematics/angular               0.6.8
@schematics/update                0.6.8
rxjs                              6.0.0
typescript                        2.7.2
webpack                           4.8.3
```

### $ ng new manually-bootstrap

```
# ManuallyBootstrap

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 6.0.8.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `--prod` flag for a production build.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI README](https://github.com/angular/angular-cli/blob/master/README.md).

```

***

### $ ng serve
```
usage: ng serve <project> [options]
options:
  --aot 
    Build using Ahead of Time compilation.
  --base-href 
    Base url for the application being built.
  --browser-target 
    Target to serve.
  --common-chunk 
    Use a separate bundle containing code used across multiple bundles.
  --configuration (-c)
    Specify the configuration to use.
  --deploy-url 
    URL where files will be deployed.
  --disable-host-check 
    Don't verify connected clients are part of allowed hosts.
  --eval-source-map 
    Output in-file eval sourcemaps.
  --hmr 
    Enable hot module replacement.
  --hmr-warning 
    Show a warning when the --hmr option is enabled.
  --host 
    Host to listen on.
  --live-reload 
    Whether to reload the page on change, using live-reload.
  --open (-o)
    Opens the url in default browser.
  --optimization 
    Defines the optimization level of the build.
  --poll 
    Enable and define the file watching poll time period in milliseconds.
  --port 
    Port to listen on.
  --prod 
    Flag to set configuration to "prod".
  --progress 
    Log progress to the console while building.
  --proxy-config 
    Proxy configuration file.
  --public-host 
    Specify the URL that the browser client will use.
  --serve-path 
    The pathname where the app will be served.
  --serve-path-default-warning 
    Show a warning when deploy-url/base-href use unsupported serve path values.
  --source-map 
    Output sourcemaps.
  --ssl 
    Serve using HTTPS.
  --ssl-cert 
    SSL certificate to use for serving HTTPS.
  --ssl-key 
    SSL key to use for serving HTTPS.
  --vendor-chunk 
    Use a separate bundle containing only vendor libraries.
  --watch 
    Rebuild on change.
```

### $ ng generate
```
Generates and/or modifies files based on a schematic.
usage: ng generate <schematic> [options]

arguments:
  schematic
    The schematic or collection:schematic to generate.

options:
  --defaults 
    When true, disables interactive input prompts for options with a default.
  --dry-run (-d)
    When true, runs through and reports activity without writing out results.
  --force (-f)
    When true, forces overwriting of existing files.
  --help 
    Shows a help message for this command in the console.
  --interactive 
    When false, disables interactive input prompts.

Available Schematics:
  Collection "@schematics/angular" (default):
    appShell
    application
    class
    component
    directive
    enum
    guard
    interface
    library
    module
    pipe
    service
    serviceWorker
    universal
    webWorker
```

