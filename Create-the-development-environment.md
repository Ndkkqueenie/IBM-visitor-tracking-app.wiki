### Create the development environment

Cloud Foundry on the IBM Cloud allows several development environments. In the last course we used Command Line to deploy our Node.js application. In this skill, we take the easier approach where you don’t have to install anything on your local machine and use the online development environment.

Return to the IBM Cloud page for the application. If you are logged out, log back in and click the application's name in the dashboard as shown below:

Scroll down to continuous delivery and click Enable.

All the fields should already be filled out. All you only need to do is go to the Delivery Pipeline and create an IBM Cloud API Key. You can do that by clicking the Create button shown in the figure below.

Once the API Key appears you can go ahead and create the toolchain.

You should now have the toolchain created. Click on Eclipse Orion Web IDE to start coding your application.

Click Create new launch configuration > +.

In the Edit Launch Configuration, it will try to load the deployment settings for you. But it might set the Target as Germany by default, so you need to make sure it has your region selected. Since we selected our region as UK earlier, go ahead and choose United Kingdom in the Target field.

Once you choose your region as the target it will load the deployment settings for you. Just double check all the fields if everything is ok click on Save.

Now let’s move on to the app.js file on the left navigation menu. This is the main Node.js application code file. The index.html file is the main view file and app.js is the main back-end file in such applications.

Add the following lines of code just before the definition of variable appEnv:
app.get("/hello", /* @callback */ function(req, res) {
    res.send("Hello, world");
});
The code will look like the one in the figure below.

Once you add it you can go ahead and click on the play button at the top (as shown above) to apply the changes.
The application will start deploying and you will see the screen below.

Wait until you see the green circle again. It means that the application was restarted with the new code.

Go back to the application tab and add /hello at the end of the URL. See that you get a “Hello, world” message as shown below:
 "Hello, world" page

Great! You have successfully set up your deployment environment and deployed your Hello World program using an online IDE.

Now let’s try to understand the source code we just played around with in the app.js file.

The first line is ignored by the JavaScript interpreter since it is a comment. A comment in programming is a readable explanation or annotation for whoever is looking at the code. Its purpose is usually to make the code easier to understand or to make the compilers and interpreters ignore certain sections of code.

This particular comment is here to inform you that the IBM Console editor includes the Eslint utility to identify potential errors in the code. This directive tells that utility to treat the JavaScript as Node.js (server-side JavaScript) code. You can read more about the Eslint utility here.

/*Eslint-env node*/
In JavaScript comments are denoted either by using the /* */ tags to ignore a block of the code or by typing a double slash (//) at the beginning of the line to ignore that line:

//------------------------------------------------------------------------------
// node.js starter application for Bluemix
//------------------------------------------------------------------------------
Node.js is the runtime environment. The web server package is Express. Express is a web application framework to provide a back-end and a way to manage it for the Node.js application. You can read more about it here. The way you use a package in Node.js is to use the require() function with the package name (assuming the package is declared in the package.json file). The require() function usually returns a specified module.

// This application uses express as its web server
// for more info, see: http://expressjs.com
`var express = require('express');`
The cfenv module provides Cloudy Foundry information. It is used later to get the port number to which the web server needs to listen, and the URL it is serving.

// cfenv provides access to your Cloud Foundry environment
// for more info, see: https://www.npmjs.com/package/cfenv
`var cfenv = require('cfenv');`
The next step is to create a Hypertext Transfer Protocol (HTTP) server. HTTP is the protocol used by World Wide Web (WWW) that defines how messages are exchanged within the WWW and how to respond to these messages. If you load a URL online, the web page is loaded up after an HTTP command is sent to the web server to get the page.

// create a new express server
`var app = express();`
This is how we tell Express to serve static files from a directory. If you open the public directory in the editor, you will see the index.html file that is part of the default application.

// serve the files out of ./public as our main files
`app.use(express.static(__dirname + '/public'));`
The app.get call specifies how to handle requests for a particular path. The call has two parameters – a parameter is a variable that is used to pass information between functions. The path (“/hello”) is the first parameter and the second parameter is an anonymous function to call when the path is requested. So this basically means that whenever the app sees the word “hello” in its URL path, it will call this anonymous function (function with no name that is defined at runtime). This function has two further parameters: a request object that includes the HTTP request, and a response object used to send back a response (in our case is responds with the text “Hello, world”).

The callback function just uses the res.send function to send a constant string, the traditional “Hello, world”.

The /* @callback */ comment is for Eslint. Normally, Eslint would report that a function has an unused parameter and suggest you remove it. However, the parameters of callback functions are set by the calling code (here, Express). In this case, some path callbacks require both parameters.

`app.get("/hello", /* @callback */ function(req, res) {`
    `res.send("Hello, world");`
`});`
The variable appEnv gets the Cloud Foundry environment. This is how the IBM Cloud infrastructure communicates with the application. You can read more about this here.

view sourceprint?
// get the app environment from Cloud Foundry
`var appEnv = cfenv.getAppEnv();`
`// start server on the specified port and binding host`
`app.listen(appEnv.port, '0.0.0.0', function() {`
    `// print a message when the server starts listening`
    `console.log("server starting on " + appEnv.url);`
`});`
