We can use interpolation to bind component class properties to view template. Another option to achieve exactly the same thing is by using Property binding.


![image](https://user-images.githubusercontent.com/101117180/189315906-902333e1-0504-4ae7-ab56-158c428e4d3a.png)



From security standpoint, Angular data binding sanitizes malicious content before displaying it on the browser. Both interpolation and property binding protects us from malicious content.

In the example below we are using interpolation. Notice the malicious usage of `<script>` tag.

![image](https://user-images.githubusercontent.com/101117180/189318238-f60f99db-a9ae-4245-a4e3-b9ba0c05f716.png)

Angular interpolation sanitizes the malicious content and displays the following in the browser
`Hello <script>alert("Hacked");</script> World`

using property binding : `'<div [innerHtml]="badHtml"></div>'`

Property binding sanitizes the malicious content slightly differently and we get the following output, but the important point to keep in mind is both the techniques protect us from malicious content and render the content harmlessly.
`Hello alert("Hacked"); World`