### The Visitor Log

The main data structure of the application is a visitor log. Let’s try it out and see how it looks.

You can see the source code with the code that declares and manipulates the visitor log here. Copy this code and replace it with the code in your current app.js and then click the play button to restart the application.
You can see the current visitor log by adding the text: test/visitors at the end of your application URL. 

The text you see on the page is called JavaScript Object Notation (JSON). Some browsers format it as shown above however sometimes the output might look like this raw data:

You can it more readable by using a JSON formatter such as this one. Just copy and paste the raw data that you will get (like the one in the figure above) into this link and it will be formatted to something you can understand.

### To see the visitor log for our sample application instance, click here.
Let’s try to understand what this log tells us. This visitor log is an associative array (also called a hash table, or an object). Associative arrays have key-value pairs. Instead of storing data in a linear way like with the normal arrays (array[0]=“Bill Hamm”), here you store the data as a collection and assign it one unique value. You can later call these values from anywhere using a particular syntax. The associative array here has keys which are visitor names (for example: “Bill Hamm”). The value for each of these keys (visitor names) is itself another associative array, which can have two attributes (keys):
arrived - The last time the visitor arrived at the office. This attribute does not exist if the visitor is not currently in the office.
history - The visitor's history, an array of associate arrays with the start and end times of previous visits. This attribute does not exist during the first visit to the office.
As you can see in the previous figures that we already have some sample data for testing purposes. This data was defined in the code that we used earlier, here is the code snippet:
// Visitors data structure
`var visitors = {`
    `"Bill Hamm": {`
        `arrived: new Date(Date.now() - 1000*3600*2)`
    `},`
    `"Deborah Lapidot": {`
        `arrived: new Date(Date.now() - 1000*3600),`
        `history: [`
            `{`
                `arrived: new Date(Date.now() - 26*1000*3600),`
                `left: new Date(Date.now() - 24*1000*3600)`
            `}`
        `]`
    `},`
    `"Ehud ben-Gera": {`
        `history: [`
            `{`
                `arrived: new Date(Date.now() - (3*24+3)*1000*3600),`
                `left: new Date(Date.now() - (3*24-1)*1000*3600)`
            `},`
            `{`
                `arrived: new Date(Date.now() - (2*24+2)*1000*3600),`
                `left: new Date(Date.now() - (2*24-5)*1000*3600)`
            `}                   `
        `]`
    `}   `
`};`
Most of it is a standard JavaScript object definition, but the dates, instead of being constants, are now assigned to a short amount of time before the application’s start. Date.now() is the number of milliseconds between now and a fixed point in time (midnight January 1st 1970 GMT). So Bill Hamm's arrival time is two hours before this code is executed when the application starts. You can read more about the Date object here.
"Bill Hamm": {
    arrived: new Date(Date.now() - 1000*3600*2) 
},

### Reading the visitor log
When displaying the visitor log, we might want to display all of it, or we might want to display just the current visitors, those that are currently in the office. Also, it can be useful to get the names of all the visitors, all the visitors currently in the office, or all those who currently aren't, without their full information. These are the functions that implement these requirements:

To get the list of visitor names, all we need is to get the keys of the visitors object. The function to do this is Object.keys. Note that the function syntax here is the new one:
var Function_Name = (Parameter_1, Parameter_2, …, Parameter_N) => 
{
    <<Function code goes here>> 
}
To get a subset (either those who are in the office or those who aren't), use the filter() function. It returns an array of elements that pass a particular test. It gets one parameter, a function. This function gets an item from the list as a parameter and returns whether or not that item should be a member of the filtered list. In our case we are trying to filter out all the visitor names that have the arrived in the office (in coding: those whose arrived values are not equal to undefined). This function is an array method (so you can call it on any list, such as the one returned by visitorNames).
When a function literal is a single expression, there is no need to enclose it in curly brackets ({}) and have a return statement. You can just enter the expression.
``var currentVisitorNames = () => {
    return visitorNames().filter((name) => visitors[name].arrived !== undefined);
};``
By using the filter() function we just got the list of names who have arrived in the office but not their details that were there in the default visitor log. It is a bit more complicated to get the list of current visitors with their information, with the names as keys.
Then next step is to create list with of currently present visitors called currentVisitorList. This function uses the map() function to retrieve the information for each user in the list of current visitors. This function receives a function as a parameter, similar to filter() function. However, instead of deciding whether a value will be in the output or not, the function in map is used to transform the values:
It creates a new array
This array is populated with the mapping function results
Every time the mapping function is executed, it receives the data of the currently present visitor and puts it an object
Afterwards, these objects are put in a list in the same order as the original values
You can learn more about this function here. In this case, for each name we get a structure with the user information. For example, if you add /test/currentVisitorList at the end of your application URL, you will get the list of current visitors with their information that we got using the mapping function.
var currentVisitorList = () => {
    return currentVisitorNames().map((name) => {
        var retVal = {};
        retVal[name] = visitors[name];
        return retVal;
    });
};
Figure 4. currentVisitorList
Figure 4. currentVisitorList
This list has the information we need. However each user is in a separate object. It makes a lot more sense to use the same format we use in the visitors variable, one object with each user being a separate attribute
The final step is to turn the list of current visitors in a single object. To achieve that, we use the reduce() function. If the list it receives has one item, it returns that item. If it has two items, it runs the parameter function on them and returns the result. If there are more, it runs the parameter function on two of them, then on that result and another one, until there is only a single value left. You can read more about the function here.
var currentVisitors = () => {
    return currentVisitorList().reduce((a, b) => {
        var bKey = Object.keys(b)[0];
        a[bKey] = b[bKey];
        return a;
    });
};
To create the combined object, we first need the key of the new object, the one from the list which only has a single attribute for a single user (var bKey = Object.keys(b)[0];).
We add this value to the original object, the one in which we accumulate all the users (a[bKey] = b[bKey];). Then we finally return it.

### Updating the visitor log
There are two way to make modifications to the visitor log. A user may be logged in when the enter the office or logged out when they leave.

For these functions we have a get function and a set function to interact with the visitors variable. The get function gets the details of a visitor when it is given a name and the set function sets a new visitor or updates existing details of a visitor when given a name and its value. The purpose of these functions is to make it easy to modify the application to use a different data storage, for example a database, in the future.

var getVisitor = (name) => visitors[name];
var setVisitor = (name, values) => visitors[name] = values;
Let us look at the logout() function now by breaking it down line by line:

The log out function is relatively simple. First, we store the details of that particular visitor in a new variable oldRecord.
var logOut = (name) => { 
var oldRecord = getVisitor(name);
Then we check if the visitor even exists, if the name is not found, then we return text saying that there is an error.
if (oldRecord === undefined)
return `Error, ${name} is unknown`;
Next, we check whether the user has an arrived attribute. If the user doesn't have it, his user is not currently in the office and cannot be logged out. Report an error.
if (oldRecord.arrived === undefined)
return `Error, ${name} is not logged in`;
If the is no error till now it means the visitor is in the system and is logged in. Then the only attribute in the old record that is still relevant is history. We need to keep it and add a new value to it. However, if this is the first visit there might be no history yet. In such a case, the history is empty.
var history = oldRecord.history;
// If this is the first visit
if (history === undefined) 
    history = [];
The unshift function adds a new value at the beginning of an array. This is the behavior we want here, because the latest visits are more likely to be relevant, so it is best if the array is sorted in reverse chronological order. You can read more about this function here.
history.unshift({
    arrived: oldRecord.arrived,
    left: new Date(Date.now())
});
The only attribute for a visitor who is not currently logged on is history. So we set the visitor’s new history by utilizing the setVisitor function.
setVisitor(name, {history: history});
    return `OK, ${name} is logged out now`;
};
The log in function has a similar concept except that here it creates a new record with the existing history and an arrived attribute with the current time.
var logIn = (name) => {
    var oldRecord = getVisitor(name);
    var history;
When you have multiple conditions, and you only want the first one that is true to be processed, you can use this syntax:
if <condition A> <action A> else if <condition B> <action B> else if <condition C> <action C> … else <default action>
Because of the else if statements, once a condition is evaluated as true the action for it happens and the rest of the conditions are skipped.
Here we need to check if there is an existing entry before we check if it has an arrived attribute because it is an error to check for attributes of an undefined value.
    // First time we see this person
    if (oldRecord === undefined)    
        history = [];   // No history
 
    // Already logged in    
    else if (oldRecord.arrived !== undefined) 
        return `Error, ${name} is already logged in`;
 
    // Not logged in, already exists
    else history = oldRecord.history;
 
    setVisitor(name, {
        arrived: new Date(Date.now()),
        history: history
    }); 
    return `OK, ${name} s logged in now`;  
};

### Testing
The code above looks like it should work, but it is best to test it before proceeding. For testing purposes, various paths under /test return the results of the above functions. Doing this relies on testFunctions, which is a JSON that has paths and their associated functions. The functions in this object do not receive any parameters, and return the information that is sent to the user. To enable the testing of functions that do require parameters, such as logIn(), they are wrapped in the table within a definition that does provide the necessary parameters. That way, the code that uses the table does not need to specify any parameter values.

var testFunctions = [
The first few lines are simply function names for functions that do not accept parameters. There is no need to wrap them.

{path: "visitorNames", func: visitorNames}, 
{path: "currentVisitorNames", func: currentVisitorNames},   
{path: "nonCurrentVisitorNames", func: nonCurrentVisitorNames},     
{path: "currentVisitorList", func: currentVisitorList},     
{path: "currentVisitors", func: currentVisitors},
The /test/visitors path that we tried earlier does not actually show the output of a function, but a variable. However, the code that uses the table expects a function – so we wrap it in a function.

{path: "visitors", func: () => visitors},
The logIn and logOut functions do get a parameter, a user name. To run the simple tests we need here, we use a fixed username - Avimelech ben-Gideon.

    {path: "logIn", func: () => logIn("Avimelech ben-Gideon")},
    {path: "logOut", func: () => logOut("Avimelech ben-Gideon")} 
];
This is the code that registers the handlers. It prepends /test/ to the path and creates a function that calls the function from the table and then sends the response to the browser.

testFunctions.map((item) => 
        app.get(
            `/test/${item.path}`, 
            /* @callback */ function(req, res) {
            res.send(item.func());
        }
    )
);
To actually test the application, first go to /test/logOut to log out the non-existent Avimelech ben-Gideon account and see the error code.

Figure 5. Test case: logging out without logging in
Figure 5. Test case: logging out without logging in
Then go to /test/logIn twice. The first attempt should succeed and the second one fails.

Figure 6. Test case: logging in
Figure 6. Test case: logging in
Figure 7. Test case: logging in after logging in
Figure 7. Test case: logging in after logging in
Then go to /test/logOut twice to see the first attempt succeeds and the second one fails

Figure 8. Test case: logging out
Figure 8. Test case: logging out
Figure 9. Test case: logging out after logging out
Figure 9. Test case: logging out after logging out
After you do these steps, and maybe log in and log out a few more times, go to /test/visitors to see the JSON data for the visitor log and copy paste this into the JSON formatter you will see something like this:

Figure 10. Test case: getting visitors' JSON
Figure 10. Test case: getting visitors' JSON
Finally, you can also look at the other function URLs, such as /test/currentVisitorNames, to see that it shows the correct information. Just Log In/Out and see if the currentVisitorNames variable is updated properly. Note that if you look at those paths on the sample application there might be excess information from other readers of this article.