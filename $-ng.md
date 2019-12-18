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

### $ ng build
```
Compiles an Angular app into an output directory named dist/ at the given output path. Must be executed from within a workspace directory.
usage: ng build <project> [options]

arguments:
  project
    The name of the project to build. Can be an application or a library.

options:
  --aot 
    Build using Ahead of Time compilation.
  --base-href 
    Base url for the application being built.
  --build-event-log 
    **EXPERIMENTAL** Output file path for Build Event Protocol events
  --build-optimizer 
    Enables '@angular-devkit/build-optimizer' optimizations when using the 'aot' option.
  --common-chunk 
    Use a separate bundle containing code used across multiple bundles.
  --configuration (-c)
    A named build target, as specified in the "configurations" section of angular.json.
    Each named target is accompanied by a configuration of option defaults for that target.
    Setting this explicitly overrides the "--prod" flag
  --cross-origin 
    Define the crossorigin attribute setting of elements that provide CORS support.
  --delete-output-path 
    Delete the output path before building.
  --deploy-url 
    URL where files will be deployed.
  --es5-browser-support 
    Enables conditionally loaded ES2015 polyfills.
  --eval-source-map 
    Output in-file eval sourcemaps.
  --extract-css 
    Extract css from global styles into css files instead of js ones.
  --extract-licenses 
    Extract all licenses in a separate file.
  --fork-type-checker 
    Run the TypeScript type checker in a forked process.
  --help 
    Shows a help message for this command in the console.
  --i18n-file 
    Localization file to use for i18n.
  --i18n-format 
    Format of the localization file specified with --i18n-file.
  --i18n-locale 
    Locale to use for i18n.
  --i18n-missing-translation 
    How to handle missing translations for i18n.
  --index 
    Configures the generation of the application's HTML index.
  --lazy-modules 
    List of additional NgModule files that will be lazy loaded. Lazy router modules will be discovered automatically.
  --main 
    The full path for the main entry point to the app, relative to the current workspace.
  --named-chunks 
    Use file name for lazy loaded chunks.
  --ngsw-config-path 
    Path to ngsw-config.json.
  --optimization 
    Enables optimization of the build output.
  --output-hashing 
    Define the output filename cache-busting hashing mode.
  --output-path 
    The full path for the new output directory, relative to the current workspace.
    
    By default, writes output to a folder named dist/ in the current project.
  --poll 
    Enable and define the file watching poll time period in milliseconds.
  --polyfills 
    The full path for the polyfills file, relative to the current workspace.
  --preserve-symlinks 
    Do not use the real path when resolving modules.
  --prod 
    Shorthand for "--configuration=production".
    When true, sets the build configuration to the production target.
    By default, the production target is set up in the workspace configuration such that all builds make use of bundling, limited tree-shaking, and also limited dead code elimination.
  --profile 
    Output profile events for Chrome profiler.
  --progress 
    Log progress to the console while building.
  --rebase-root-relative-css-urls 
    Change root relative URLs in stylesheets to include base HREF and deploy URL. Use only for compatibility and transition. The behavior of this option is non-standard and will be removed in the next major release.
  --resources-output-path 
    The path where style resources will be placed, relative to outputPath.
  --service-worker 
    Generates a service worker config for production builds.
  --show-circular-dependencies 
    Show circular dependency warnings on builds.
  --skip-app-shell 
    Flag to prevent building an app shell.
  --source-map 
    Output sourcemaps.
  --stats-json 
    Generates a 'stats.json' file which can be analyzed using tools such as 'webpack-bundle-analyzer'.
  --subresource-integrity 
    Enables the use of subresource integrity validation.
  --ts-config 
    The full path for the TypeScript configuration file, relative to the current workspace.
  --vendor-chunk 
    Use a separate bundle containing only vendor libraries.
  --vendor-source-map 
    Resolve vendor packages sourcemaps.
  --verbose 
    Adds more details to output logging.
  --watch 
    Run build when files change.
  --web-worker-ts-config 
    TypeScript configuration for Web Worker modules.
```
