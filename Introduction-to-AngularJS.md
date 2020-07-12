### Introduction to AngularJS
AngularJS is one of the most popular cross-platform JavaScript libraries because it is fast, small in size and feature-rich with its main goal being to simplify web app development. AngularJS uses HTML5 language to express your application and components clearly.

AngularJS is mainly used for data binding and making your HTML5 pages dynamic. It injects new tags in the HTML5 files to minimize the impedance between the static document-centric HTML and the dynamic application needs. AngularJS teaches the browser a new syntax by injecting special HTML5 attributes called directives.

AngularJS offers a modularized structure while you are building your application, which is useful when the application grows in size and complexity.

It is also very in line with reactive programming. Whenever the user clicks a button, the application quickly reacts to this event and updates the model as required. We will see also see reactive programming in action later on in the course.

### Advantages of using AngularJS
The advantages of using AngularJS include:

**Registering callbacks:** The main purpose of callbacks is to handle the response for any request. Instead of writing the response within the same function and having thousands of lines of code, the developer can register the callback function and implement this function anywhere in the JavaScript file. This feature makes your code more organized and helps you concentrate on the code that the application uses.
Load/unload UI data programmatically: By using AngularJS, the developer can retrieve data from the back-end and display it in the front-end. When the data changes at the back-end side, the UI is automatically changed with the updated data.

**Wrap AJAX calls:** AngularJS wraps all AJAX calls. For example, instead of using an AJAX call to start a web service and implement the callbacks, AngularJS wraps this implementation in one line of code.

### AngularJS components

**Controllers:** The AngularJS application is managed by controllers. The controller is defined in the application by using the ng-controller parameter. A controller is a JavaScript object that is created by the JavaScript standard constructor. In HTML, you can define the controller by adding the ng-
**controller parameter:**
<body ng-app="myApp" ng-controller="myCtrl">

**Services:** A service is a function or object that is available or limited to the application. The developer can create their own service or use a built-in service in AngularJS. The target of the service is to perform pure business logic.

**Scopes:** This component is the main binding element between the view and the controller. The scope is used in the view and the controller to update the value of the object that was bound earlier.

**Directive:** AngularJS can extend external HTML by using new attributes called directives. Many built-in directives are available in AngularJS that you can use immediately in your application, such as ng-app, ng-model, and ng-init. The ng-init directive is responsible for initializing the application data.

**Model:** This component is a directive that binds the value of HTML controls, such as <input>, <select>, and <textarea>, to the application data. It is mainly used in the HTML file where it binds the data value from the controller with the view.

**Module:** AngularJS module defines the application. It contains the parts of the application and acts as a container for the entire application.