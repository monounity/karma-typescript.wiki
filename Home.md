# Roadmap

## 2.1

* **Done**
  * Jsx/React support
  * Angular2 support
  * Compile on Karma startup, incremental compile on change with diagnostics
  * Automatic loading of modules from node_modules
  * Logic for importing css|less|sass with modules loader
  * Custom browser module loader (not depending on karma-commonjs anymore)
  * Optimized ast walker

* **In progress**

  * Use local project tsconfig

* **In the pipe**

  * Support for Typescript 2.0 types
  * Automatic loading from node_modules/@types
  * Compiler options in karma.conf.js
  * Browserify support
  * Target ES6

## 2.2

* Upgrade to remap-istanbul 0.6.5 when released (as a dependency, not bundled)
* Convert karma-typescript sourcecode to Typescript