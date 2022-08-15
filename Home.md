
# Angular

## Introduction

Angular is 
* A JavaScript framework
* For building client side applications(User interface)
* Use HTML,CSS and TypeScript(Enhanced version of JavaScript)

Why Angular and not some other JavaScript framework?
* Angular makes our HTML more expressive. We can embed features, such as if conditions, for loops, and local variables, directly into our HTML.
* Angular has powerful data binding that lets us connect data directly to our UI
* Angular promotes modularity. We build our applications as a set of building blocks, making it easier to create and reuse content.
* Angular has built‑in support for communication with a back-end server. This makes it easy for our web applications to get and post data or execute server-side business logic

![image](https://user-images.githubusercontent.com/101117180/184624470-3e5e04ec-e7b7-491a-90aa-ad2dcf1dfe6f.png)

## Anatomy of an Angular Application
Angular application is comprised of 
* a set of components 
* services that provide functionality across those components, services such as accessing data from a back‑end server, performing tax calculations, or standard logging or exception handling. 

![image](https://user-images.githubusercontent.com/101117180/184625321-b2e500a7-4cb3-4e88-8081-c19d073c80de.png)

What is an Angular component?
![image](https://user-images.githubusercontent.com/101117180/184625565-a2917d78-e6ad-4fb8-8eb4-f21d7530d4d0.png)
**Template ** 
* HTML defining a view for the application
* Everything we want to display to the user is defined in a template
* Think of a template as your application's user interface, or UI
* use Angular binding and directives in the HTML to power up the view

**Class **
* Code associated with a view
* class is created with TypeScript
* class contains the properties, or data elements, available for binding to the view and methods which perform actions for the view, such as responding to a button click. 
* Think of a component class as the code behind your user interface. 
* The property variables hold the data to display in your UI. 
* The methods define any logic or operations.

**Metadata**
* provides additional information about the component to Angular
* metadata is simply extra data about a component
* It is this metadata that defines this class as an Angular component
* The metadata is defined with a decorator
* A decorator is a function that adds metadata to a class, its members, or its method arguments

![image](https://user-images.githubusercontent.com/101117180/184625765-2bd014bd-6e07-4930-ade9-1fa9cfe0b286.png)

## Sample Application
**Rule**
* build a component for every web page
* app component that ties our application pieces together 
> * often has the menu, toolbars, and other application‑wide features, and it provides links to navigate to the other pages of the application
* build a component for any reusable UI elements(We can then reuse these components within our other components)
> * E.g. build a reusable search component with the text box and search button or maybe a password confirm password component with text boxes and validation logic.
* need an index.html file. This is the file that is downloaded by the browser when a user accesses our application 
* Data service

![image](https://user-images.githubusercontent.com/101117180/184626570-02d0c467-33a3-4b4f-99eb-4be505dae89b.png)
> > > > > > > > > > > > > > > > > > > > Sample Application Architecture 
