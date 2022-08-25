## What Is a Component?

Component is a view defined in a template, its associated code defined with the class, and metadata defined with a decorator.

![image](https://user-images.githubusercontent.com/101117180/184667530-72a82af2-4122-4a47-be0a-169c743269b1.png)

**Template**
* It lays out the user interface fragment defining a view for the application.
* It is created with HTML and defines what is rendered on the page
* Use Angular binding and directives in the HTML to power up the view

**Class**
* The class is created with TypeScript. 
* The class contains the properties or data elements available for use in the view.
* The class also contains methods, which are the functions for the logic needed by the view

**Metadata**
* It provides additional information about the component to Angular.
* It is this metadata that defines this class as an Angular component.
* The metadata is defined with a decorator. A decorator is a function that adds metadata to a class

![image](https://user-images.githubusercontent.com/101117180/184668816-22997786-ad96-4ee4-8106-1005b4992eaf.png)

## Creating the Component Class
* Class is a construct that allows to create a type with properties that define the data elements and methods that provide functionality.
* Define a class using the class keyword followed by the class name

**Naming Convention**
> * Name each component class with a feature name, then append the word component as the suffix
> * Root component for an application should be called as **AppComponent** 
* **export** keyword exports the class to other components in the application
* Within the body of the class are the properties and methods

**Property**
> * A property defines a data element associated with the class
> * Property name is the noun describing the data element
> * It is in camelCase whereby the first letter of the name is lowercase
> * Using TypeScript's strong typing, we follow the property name with a colon and its data type

**Methods**
> * Methods are normally defined within the class body after all of the properties. 
> * Method names are often verbs that describe the action the method performs.
> * Method names are also in camelCase, whereby the first letter of the name is lowercase.

![image](https://user-images.githubusercontent.com/101117180/186681982-4accd7df-12d8-4879-97d6-554e4e820f65.png)

## Defining the Metadata with a Decorator
* A class becomes an Angular component when we give it component metadata. 
* Angular needs that metadata to understand how to instantiate the component, construct the view, and interact with the component. 
* Define a component's metadata with the Angular component function.
* In Typescript, methods are attached to class as decorators

**Decorator**
> * It is a function that adds metadata to a class, its members, or its method arguments
> * A decorator is a JavaScript language feature that is implemented in TypeScript.
> * The scope of the decorator is limited to the feature that it decorates. 
> * A decorator is always prefixed with an @ sign.
> * Angular has several built‑in decorators to provide additional information to Angular. 
> * Apply a decorator by positioning it immediately in front of the feature we are decorating.
> * no semicolon 
* Use the **@Component** decorator to identify the class as a component
* Since the decorator is a function, we always add parentheses. 
* Pass an object to the component function with the curly braces

**Selector**
> * The selector defines the component's directive name. 
> * A directive is simply a custom HTML tag. Whenever this directive is used in the HTML, Angular renders this component's template.

* A component should always have a template

**Template**
> * Define the layout for the user interface fragment or view managed by this component. 
> * The double curly braces indicate data binding

![image](https://user-images.githubusercontent.com/101117180/186688575-0df9daf4-3727-4262-b85e-021dea705742.png)

## Importing What We Need
* Before we use an external function or class, we define where to find it
* **import** statement
* Allows us to use exported members from:
> * Other files in our application
> * Angular framework
> * External JavaScript libraries

![image](https://user-images.githubusercontent.com/101117180/186691366-b728e2b9-057b-4a57-a31e-75441cd82579.png)

## Bootstrapping Our App Component