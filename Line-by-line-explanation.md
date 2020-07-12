Line by line explanation

Let’s start by a quick reminder that the syntax for a comment in HTML is:

<!-- comment -->
For example:

<!-- jQuery -->
Knowledge of jQuery library is a prerequisite for working with AngularJS. It can be embedded in the page using the following line of HTML code:

<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
The <script src...> syntax imports JavaScript from a URL. In this case, it imports the minimized (optimized for bandwidth, not readability) version of the jQuery library. You can find the readable version of jQuery here, but it is not necessary to read or understand it to use AngularJS. It is just necessary to import it so its features will be available for AngularJS to use.

The Bootstrap theme is what will define the application's look and feel. To learn how to use Bootstrap, you can view the sample and read the source code to see how different items are created. To be able to use Bootstrap, we include the following CSS and JS files in our application:

<!-- Bootstrap -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap.min.css">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap-theme.min.css">
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/js/bootstrap.min.js"></script>
AngularJS is the library that we use for reactive programming. It can be embedded in the page using the following line of HTML code:

<!--  Angular  -->
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.js"></script>
AngularJS has additional modules. One of them, sanitize, is used to display HTML from potentially dangerous sources. It cleans the HTML code and parses it into tokens and only allows markup to render. This is to make sure the markup contains no dangerous scripting expressions. We will need it later. To include it in the page, copy the following piece of HTML code:

<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular-sanitize.js"></script>

**Here's the command to create an Angular module**:

var myApp = angular.module("myApp", ['ngSanitize']);

One of the most important concepts in Angular is the scope. The scope variable contains most of the controller functions, and the variables that are displayed to the user, it is considered to be the Model of an AngularJS application. We know that an AngularJS app consists of Model, View and Controller, where View will be our HTML file, Model is the data available for the View and Controller has the JavaScript functions that modifies the data.

It is not necessary to access the scope from outside a controller, but var scope; is useful for debugging purposes.

This call creates the controller and runs the provided function with the parameter $scope, which is the scope for that controller.

myApp.controller("myCtrl", function($scope) {
    // Make the scope available outside the controller, 
    // which is very useful for debugging
    scope = $scope;
The variable shown below is going to be the same as visitors on the server side. For now, just put a dummy value of “b” in it:

$scope.visitors = {a: "b"};
The loginUser variable is the model for a text field, into which the user will type the name of a visitor (you will see how it links to the text box when we get there).


**Logging in text-box**
Because of this, the text field and the variable will always have the same value. If one changes, AngularJS changes the other.

$scope.loginUser = "";
The following function reads visitors from the server side and updates it in the client.

$scope.refreshVisitors = () => {
The variable $ is a data structure that contains the jQuery functions. One of them, $.ajax, (Asynchronous JavaScript And XML) can read data asynchronously which means it does not occur at regular intervals and can therefore run anytime the user clicks Log on. We call it here to read the visitors data structure. Because app.js does not provide a content type, we specify the data type here:

$.ajax({
    url: "/test/visitors",
    async: true,
    dataType: "json",

This is the callback function – a function which is passed to another function as an argument and then used there to complete a particular task. Because the data type is JSON, it receives a parsed JavaScript object as the parameter. It sets the scope variable to the new value, and then calls $scope.$apply. Whenever a variable in a reactive programming framework such as AngularJS changes, it is necessary to figure out what other items based on that variable need to change. Normally AngularJS can do this for us, but in the case of changes coming asynchronously from a callback function it can't.
 Therefore we need to call $scope.$apply to apply all the changes manually.

        success: (obj) => {
            $scope.visitors = obj;
            $scope.$apply();
        }
    });
};
Refresh the visitors now (when the controller is created) and use the setInterval function to do it every minute.

$scope.refreshVisitors();
 
// Refresh visitors every minute (in case somebody 
// else changes it)
setInterval($scope.refreshVisitors, 60*1000);
This function makes a lot more sense where it is called, as it returns the current time in milliseconds since the beginning of the epoch. The reason that this function is required is explained later where it is used.

// Date.now() doesn't function correctly inside {{}}, so
// use this
$scope.now = () => Date.now().valueOf();
This function logs a visitor out. It does this by calling the URL of the web page in the same way as we called it in the previous course. The function to log a visitor in is almost identical (the only difference is the URL), so it is not shown here.

// Log a visitor out (ask the server to do it, then refresh 
// the visitors data structure)
$scope.logout = name => {
    $.ajax({
The visitor name is likely to contain characters that are invalid in a query string. The encodeURI function escapes those characters so that the query will be valid and the app.js code finds the correct visitor name.

        url: `logout?user=${encodeURI(name)}`,
        async: true,
        success: () => $scope.refreshVisitors()
    });     
};
A lot of the functions that we developed in app.js in the previous course are also useful here. This is one of the advantages of using Node.js for web applications, since you can often reuse the same code in the server and the client as they are both from JavaScript.

// Functions from app.js
      
    $scope.visitorNames = … 
    $scope.currentVisitorNames = … 
    $scope.nonCurrentVisitorNames = … 
    $scope.tdiffToString = …
The function below is a bit different from the app.js version. In the app.js version, it is enough to use Date(value) to get the string representation of the time and date. However, because it reuses the Date object and the way AngularJS organizes the evaluation, if we use the same function here all the displayed dates will be the same. To prevent this, we create a new Date object every time. We also organize the returned dates into HTML rows and columns.

$scope.histEntryToRow = (entry) => {
    return `<tr>
            <td>${new Date(entry.arrived)}</td>
            <td>${new Date(entry.left)}</td>
            <td>${$scope.tdiffToString(entry.left –
entry.arrived)}</td>
            </tr>`;
          
    };
This function is also different because the client-side code uses the Bootstrap theme. Instead of specifying directly how the table should look, it uses Bootstrap classes that does it for us.

    // Given a history, create a table with it
    $scope.histToTable = (history) => {
…           
        return `<details>
            <table class="table table-condensed table-border">
                <tr>
  
…
`;
    };
});
</script> 
      
</head>
The body tag includes two AngularJS attributes, one for the module (ng-app) and the other for the controller (ng-controller). Complex Angular applications can have multiple controllers.

<body ng-app="myApp" ng-controller="myCtrl">
An HTML div element is a rectangular container on the page that we learned earlier in the first course of this track. A Bootstrap panel is implemented as a div with the panel class. The second class, panel-primary, specifies the color. Bootstrap uses background colors to communicate information (not just for panels, for all the theme's elements):

Sample data table
Color	Meaning
Light grey	Default
Blue	Primary
Green	Success
Light blue	Information
Orange	Warning
Red	Danger

A panel typically has two div elements inside it, a panel heading and a panel body.

<div class="panel panel-primary">
        <div class="panel-heading">
            <h3 class="panel-title">Current visitors</h3>
        </div>
        <div class="panel-body">
            <table class="table">
                <tr>
                    <th>Name</th>
                    <th></th>
                    <th>Time here</th>
                    <th>History</th>
This is where AngularJS gets involved. The ng-repeat attribute specifies that the tag, in this case a table row, is to be repeated for every value in a list. The list is the list of current visitors, and the current value is put in the name variable.

<tr ng-repeat="name in currentVisitorNames()">
<td>
When AngularJS sees the syntax {{<expression>}}, it evaluates the expression and replaces it with the result. This method is called interpolation. In this case, it means that the name of the visitor will appear in a table cell.

    {{name}}
</td>
<td>
The normal on-click attribute doesn't include AngularJS evaluation. For example, to use AngularJS the scope function logout with the ng-repeat index name, we use the ng-click attribute which allows us to call a function when this attribute is clicked.

                        <button class="btn btn-danger"
ng-click="logout(name)">
                            Logout
                        </button>
                    </td>
                    <td>
If we try to run Date.now() directly inside double brackets ({{…}}), it fails because it needs to create a new object. But if it is inside a function AngularJS runs the function tdiffToString() when it is able to do so and then it works as expected.

                        The last {{
tdiffToString(now()-visitors[name].arrived)}}                       
                    </td>
                    <td>

Here we see several new things. The first is the details tag. This tag allows us to create information that is only shown when the user clicks on it. This functionality is perfect for history, which needs to be available but is usually not relevant. Within this tag, the ng-if attribute asks AngularJS to decide if this tag should appear or not. If the condition evaluates to false, the user does not see the non-existent history table (if the user has logged in first time and has no history). Finally, because the table is HTML, we can't just put it between brackets – in such a case it will be interpreted as text, not HTML. Instead, we use the ng-bind-html attribute which adds the HTML code into the elements in a secure way using $sanitize.

Note: The ng-bind-html attribute is the reason we needed ngSanitize earlier as the attribute won’t work without the ngSanitize being initiated. This library removes links and other potentially dangerous content from HTML that might come from an untrusted source. If you need to allow certain links that go through AngularJS interpretation, there's a way to tell it to make an exception in that case.

                        <details
ng-if="visitors[name].history && visitors[name].history.length > 0"
ng-bind-html="histToTable(visitors[name].history)">
                        </details>                    
                    </td>
                </tr>
            </table>
        </div>
    </div>   <!-- current visitors -->

The next panel with the visitors that are not currently here uses the same techniques and definitions as the one above, so there's no need to explain them again.

The bottom panel for the log in is different because it needs to have a text input to let the user specify a new visitor name.
<div class="panel panel-success">
    <div class="panel-heading">
        <h3 class="panel-title">Log In a Visitor</h3>
    </div>
    <div class="panel-body">

The ng-model attribute ties (binds) an input element's value to a scope variable. This is bidirectional. Whenever the user types in the text field the value of loginUser changes, and whenever the value of loginUser changes the new value appears in the text field (as well as the button bellow it).

   <input type="text" ng-model="loginUser">
   <br />
   <button class="btn btn-success" ng-click="login(loginUser)">
           Log on {{loginUser}}
          </button>
   </div>
   </div>
</body>
</html>

That’s it! You should now be somewhat familiar with AngularJS, jQuery and Bootstrap. You can continue to play around with the code, use other Bootstrap elements or start creating your own UI from scratch.