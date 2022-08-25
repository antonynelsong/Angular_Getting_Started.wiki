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
* **Naming Convention**
> * Name each component class with a feature name, then append the word component as the suffix
> * Root component for an application should be called as **AppComponent** 
* **export** keyword exports the class to other components in the application
* Within the body of the class are the properties and methods
* **Property**
> * A property defines a data element associated with the class
> * Property name is the noun describing the data element
> * It is in camelCase whereby the first letter of the name is lowercase
> * Using TypeScript's strong typing, we follow the property name with a colon and its data type
* **Methods**
> * Methods are normally defined within the class body after all of the properties. 
> * Method names are often verbs that describe the action the method performs.
> * Method names are also in camelCase, whereby the first letter of the name is lowercase.

![image](https://user-images.githubusercontent.com/101117180/186681982-4accd7df-12d8-4879-97d6-554e4e820f65.png)

## Defining the Metadata with a Decorator