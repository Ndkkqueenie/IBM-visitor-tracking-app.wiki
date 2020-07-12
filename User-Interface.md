### User Interface
Now since we have tested our application and the basic functionality is working, lets add some basic UI elements to make it a proper application.

Replace the code in your app.js again with the file found here. It has the same code as the previous file that we just went through except that now we are adding some lines of code for the UI.
After you have replaced the code, go to /visitors on your application to see the full visitor list.
Figure 1. List of all visitors in a table format
Figure 1. List of all visitors in a table format
You can click on the details button as shown above to see the arrived and left times for every visitor.
Go to /currentVisitors to see the current list.
Figure 2. List of current visitors in a table format
Figure 2. List of current visitors in a table format
Add users by logging users in with /login and logging out with /logout.
To see the entire user interface, go to /index.html.
Figure 3. Main page
Figure 3. Main page
Great! We have our basic UI application running. Let’s try to understand the code now.

The first difference is this instruction to the Eslint to ignore unused parameters. This is because the /* callback */ directive (ignore unused parameters only for this function call).

/* eslint-disable no-unused-params */

It is useful to know how long a visitor has been in the office, but a big number such as 5000 seconds is hard to interpret. This function below (tdiffToString) turns a time difference in milliseconds to a readable string. The input is milliseconds (msec) because that's the standard in most JavaScript functions that relate to time. In the first line of the function we turn the milliseconds to seconds.

// Given a time difference in milliseconds, return a string 
// with the approximate value
var tdiffToString = (msec) => {
    var sec = msec/1000;
Then we use an if statement to determine if the number of seconds is less than 60. If it is, the application returns a properly labeled number of seconds. So for example, if the user was in for 20 seconds the if statement will return “60 seconds”. But what if the user was in for just one second? How do we switch the word “seconds” to “second” without an “s”? For this we use the trinary operator to either add an "s" for plural or not. This operator is basically a shortcut for an if statement which takes three parameters. If the first parameter (less than 2 seconds (sec < 2)) is true, it returns the second parameter (an empty string ""). If the first parameter is false, which means that seconds is greater than 2, we need to use the plural, the operator returns the third parameter, the plural "s.” which is added to the word “second”.

if (sec < 60)
    return sec + " second" + (sec < 2 ? "" : "s");
If the number of seconds is less than 60, the function has already returned as shown above. If the number of seconds is the between 60 and 3600 (an hour), we need to return the number of minutes in the time interval. Note the use of Math.floor(), it takes any number (5.65 for example) and returns the largest whole number before it (5). It is necessary because we want to avoid reporting values like 5.23544 minutes which in our case will be “5 minutes”. Then the last part (sec < 60*2 ? "" : "s"); basically works the same way as before except that here it checks it seconds are less than 120 in which case it will only be “1 minute” without an “s”.

if (sec < 3600)
    return Math.floor(sec/60) + " minute" + (sec < 60*2 ? "" : "s");
The rest of the function, for hours and days, operates the same way.

    …
};
This is the first function that produces HTML. The user interface displays the history (arrivals, departures, and the intervening time when we click on the details tab) in an HTML table (we saw this table in the previous course)– and this function produces the rows in that table.

// Given a history entry (arrived and left times), create a table row with 
// that information
var histEntryToRow = (entry) => {
    return `<tr>
    <td>${entry.arrived}</td>
    <td>${entry.left}</td>
    <td>${tdiffToString(entry.left-entry.arrived)}</td>
    </tr>`;
};
The next function produces an entire table (if there is anything to produce, otherwise it just returns an empty string).

// Given a history, create a table with it
    var histToTable = (history) => {
        if (history === undefined)
            return "";
        if (history.length === 0)
            return "";
People don't always want to see the history. By enclosing it in a details tag we hide the history until a user decides to open it. The style attribute allows us to specify the background color to make the history tables distinct from the rest of the visitor information (which is also displayed in table form).

        return `<details>
                <table border style="background-color: yellow">
                        <tr>
                                <th>
                                        Arrived
                                </th>
                                <th>
                                        Left
                                </th>
                                <th>
                                        Time here
                                </th>
                        </tr>
                        ${history.map(histEntryToRow).reduce((a, b) => a+b)}
                </table>
        </details>`;
};
The next two functions, userToRow and usersToTable, are very similar to the way we create the history table, so we can skip going over them.

Next, visitorsHTML and currentVisitorsHTML add a heading and create the table with the appropriate user names list. Again, those functions are so similar that it is enough to see one of them.

var visitorsHTML = () => {
        return `
                <h2>Current Visitor List</h2>
                ${usersToTable(visitorNames())}
        `;
};
This function creates a login form. It uses an HTML form with the GET method. This means the parameters (in this case there is only one, user) are going to be encoded in the URL. The login attribute gives the path for the handler, which you will see later in the article.

var loginForm = () => {
        return `<h2>Log in a visitor</h2>
                <form method="get" action="login">
                        Visitor to log in: <input type="text" name="user">
                </form>`;
};
There is one substantial difference between the login form and the logout form. There is no way to know in advance which visitor is going to be logged in. It may even be somebody completely new. However, the only visitors that can be logged out are those who are currently logged in. This lets us show a list and have the user choose from it.

var logoutForm = () => {
        if (currentVisitorNames().length === 0) 
                return "No users to log out";
 
        return `
                <h2>Log out a visitor</h2>
                <ul>
                        ${currentVisitorNames()
Instead of creating a form with an input field, I decided to use links. We can do that, and simulate a GET form, because of the way a GET form returns its parameters. You have the usual URL (http://<hostname>/<<path>) followed by a question mark, then <parameter>=<value> pairs, separated by ampersands (&). The value might include characters that have a special meaning in URLs (such the ampersand), so they are escaped. This is the role of the encodeURI function.

                .map(name => `<li> 
                        <a href="logout?user=${encodeURI(name)}">${name}</a> 
                </li>`)
                .reduce((a,b) => a + b)}
        </ul>`;   
};
This function takes text, such as the HTML produced by the above functions, and turns it to a complete web page.

var embedInHTML = (str) => {
        return `<html><body>${str}</body></html>`;  
};
These two calls call the proper function to create the heading and table, embed it within a page, and respond.

app.get("/visitors", (req, res) => {
    res.send(embedInHTML(visitorsHTML()));
});
app.get("/currentVisitors", (req, res) => {
    res.send(embedInHTML(currentVisitorsHTML()));
});
These two calls are the form handlers. The parameters submitted to the form using the GET method are available in req.query. If there is no user, send the form. If there is a user, process the command for that user.

app.get("/login", (req, res) => {
    if (req.query.user === undefined)
        res.send(embedInHTML(loginForm()));
    else
        res.send(logIn(req.query.user));
});
app.get("/logout", (req, res) => {
    if (req.query.user === undefined)
        res.send(embedInHTML(logoutForm()));
    else
        res.send(logOut(req.query.user));
});
This app.get call shows everything in the application. Instead of a path there is a list of paths, which Express interprets as "this handler applies to everything in this list."

app.get(["/index.html", "/"], (req, res) => {
    res.send(embedInHTML(`
        ${loginForm()}
        <hr />
        ${logoutForm()}
        <hr />
        ${currentVisitorsHTML()}
        <hr />
        ${visitorsHTML()}
    `));    
});
If we keep this call it overrides the handler we registered – so I commented it out.

/*
// serve the files out of ./public as our main files
app.use(express.static(__dirname + '/public'));
*/
