Interpolation is all about data binding. In Angular data-binding can be broadly classified into 3 categories

![image](https://user-images.githubusercontent.com/101117180/189313368-7f79bc28-0dc6-4669-b698-23b46c480591.png)

### One way data-binding - From Component to View Template : 
To display read-only data on a view template we use one-way data binding technique interpolation. With interpolation, we place the component property name in the view template, enclosed in double curly braces: `{{propertyName}}`.

In the following example, Angular pulls the value of the firstName property from the component and inserts it between the opening and closing `<h1>` element.

![image](https://user-images.githubusercontent.com/101117180/189313867-726f3b5d-64b0-4693-82c1-36feadbf988d.png)

It is also possible to concatenate a hard-coded string with the property value `<h1>{{'Name = ' + firstName}}</h1>`

The above expression displays **"Name = Tom"** in the browser.

You can specify any valid expression in double curly braces. For example you can have `<h1>{{ 10 + 20 + 30 }}</h1>`

The above expression evaluates to **60**

The expression that is enclosed in double curly braces is commonly called as _**Template Expression**_. This template expression can also be a ternary operator.

We can also call class methods using interpolation as shown below.

![image](https://user-images.githubusercontent.com/101117180/189314654-16d8f50b-90c2-4693-9734-ff33a2c6bafe.png)

