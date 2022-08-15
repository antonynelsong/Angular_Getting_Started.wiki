## JavaScript
* It is the language for the web and is executed by all browsers
* The JavaScript language specification standard is officially called ECMAScript, or ES
* The ES versions were defined by a sequential number.
> * ES3 is supported by older browsers. 
> * ES5 is supported by most modern browsers
> * The ES6 specification was renamed ES 2015 and introduced many key new features, such as classes and arrow functions
* Transpiled
> * E.g.  Newer JavaScript features in our code must be compiled by a tool that converts the newer JavaScript syntax to comparable older syntax before the browser executes it.

## TypeScript
* Open-source language developed by Microsoft. 
* It is a superset of JavaScript, meaning all JavaScript is valid TypeScript
* TypeScript code transpiles to plain JavaScript
> * Code developed with TypeScript must be compiled and converted to comparable JavaScript syntax before the browser executes it. 
* TypeScript is its strong typing
> * meaning that everything has a data type
> * Because of this, typeScript has great tooling, including inline documentation, syntax checking, code navigation, and advanced refactoring's.
* TypeScript Playground
> * https://www.typescriptlang.org/play
* Pluralsight Course
> * "TypeScript: Getting Started"

## Installing What We Need
### Editor
* Visual Studio (VS) Code
> * Created by Microsoft
> * Runs in Linux, Windows, and OS X
> * Has numerous features that support TypeScript
 > > * Auto-completion
 > > * Intellisense
 > > * Syntax checking
 > > * Refactorings
 > > * Auto Save (File -->Preferences-->Settings-->Commonly Used-->Files: Auto Save-->set to afterDelay)
> * It's FREE
> * https://code.visualstudio.com/
> * Pluralsight Course
> > * "Visual Studio Code"

### Npm
* Node package manager
* can think of npm as two things
> * First it's an online registry or repository of open‑source and free libraries and packages
> > * It contains many JavaScript packages, such as Angular, TypeScript, and Bootstrap, which is a web styling framework
> * Second, npm is a command-line utility for interacting with that repository
> > * We can type commands such as npm install, some library name.
> > * Npm will locate the specified library in the repository and install it on your local machine in a subfolder of the current folder named mode_modules
> > * The npm command‑line utility can also execute scripts to perform tasks, such as running our application
* https://nodejs.org/en/download
* Package will be downloaded to node_modules. _Please don't check-in node_modules to source control._
* check the npm version using` npm -v`

![image](https://user-images.githubusercontent.com/101117180/184634258-def8124c-4b43-455d-a928-885ee3a5303b.png)

### package.json
* define a package.json file that lists each package we need for our Angular application
> * Angular
> > * Framework and libraries
> * Angular CLI
> > * Command line interface for Angular
> * TypeScript
> > * Programming language
> * Testing tools, linters, etc.
* Can specify the desired version of each package
* npm to use the package.json file to install all of the defined packages along with their dependencies
* In the package.json file, the list of packages is divided into two parts
> * dependencies
> > * Packages required for development and deployment
> * devDependencies
> > * Packages only required for development

![image](https://user-images.githubusercontent.com/101117180/184635193-0868ce12-e62d-44f2-b252-6ce7dfb22182.png)

* Boilerplate files(E.g. package.json)

## Setting up the Angular Application
* Navigate down to the project folder
> * The project folder contains the package.json file
* Run: `npm install`
> * To install the packages defined in the package.json file
* Run: `npm start`
> * To start the installed Angular application
> * `npm start = ng serve -o`
> > * **ng** executes the Angular CLI
> > * **serve** : CLI command (The string after the ng is the CLI command)
> > > * The serve command builds the application and starts a local web server
> > > * That allows us to serve up the application without deploying it
> > * The **-o** is a command option that opens the URL in our default browser

![image](https://user-images.githubusercontent.com/101117180/184641700-e2bb9d3c-08cc-44a3-8583-95fa601829c3.png)

* by default, Angular does not support Internet Explorer or IE
* Ctrl + C  & Exit

## Creating an Angular Application Using the Angular CLI
* The Angular CLI is included in the package.json file, so it was installed locally for the Angular project. That allows us to use the CLI to launch the application with `npm start`, which executes ng serve using the locally installed version of the Angular CLI.
* To use the `ng` command directly, we need to install it globally.
* Cmd prompt:  `npm install ‑g @angular/cli`.
![image](https://user-images.githubusercontent.com/101117180/184665139-38e8fc79-80bc-4518-8e48-aa20a2a5da32.png)

* `Ng new "projectName" --prefix pm` 
> * E.g.` ng new apm-new --prefix pm`
> * `--prefix` : define a prefix of pm for product management
* `code`
> * To open the project in VS Code