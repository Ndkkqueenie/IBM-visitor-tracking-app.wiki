### Database
There is one "slight" problem with the application. Every time that it is restarted it loses the visitor log. To solve this, we store the visitor log in a Cloudant database. The visitor name is the key, and the data (history and arrival time and date) is the value.

### Create the database
Follow these steps to create the database:

**In the IBM Cloud Dashboard, click Catalog on the top left.**
**Click on Databases on the left navigation bar then click on Cloudan**t.
Figure 1. IBM Cloud catalog
Figure 1. IBM Cloud catalog
**Name the service visitor-log and choose Use both legacy credentials and IAM under Available authentication methods and then finally click Create.**
Figure 2. Configuring Cloudant DB
Figure 2. Configuring Cloudant DB
**When the service is created, click Service credentials in the left sidebar and then click the New credential button.**
Figure 3. Setting up Cloudant DB credentials
Figure 3. Setting up Cloudant DB credentials
**Name the new credential visitor-log and leave everything else as default. Click Add.**
Figure 4. Setting up Cloudant DB credentials
Figure 4. Setting up Cloudant DB credentials
**In the credential list, click View credentials. Click the copy/duplicate icon to copy the credential and paste it to a text file.**
Figure 5. Cloudant DB credentials
Figure 5. Cloudant DB credentials
**In the left sidebar, click Manage. Then, click the LAUNCH CLOUDANT DASHBOARD button (you can also access it by using the credentials you just saved and accessing this link: https://<Add your username here>.cloudant.com/dashboard.html)**
Figure 6. Cloudant dashboard
Figure 6. Cloudant dashboard
**In the left sidebar, click the Databases icon.**
Figure 7. Cloudant databases’ window
Figure 7. Cloudant databases’ window
**Then click Create Database in the upper right, name your database visitor-log and click Create.**
Figure 8. Creating a database
Figure 8. Creating a database
**Go back to the application development environment and open the file package.json.**
**In the dependencies object, add a comma and then a line for the Cloudant package (version 1.7.x).**
**"cloudant": "1.7.x"**
**After you finish, your file will look like this:**
Figure 9. package.json
Figure 9. package.json

### Use the database
To use the database, replace app.js with this code. It uses almost the same data definitions and user interface, so it won't look different. But there is some additional code for integrating the database so if you now restart the application, the information will not be lost.
**The only thing you need to add before re-deploying the app is to add the Cloudant credentials you copied earlier intro this variable:**
var cloudantCred = {
    <<
        redacted
    >>
};
**Delete the part with <<>> and paste your credentials, it should look like this:**
Figure 10. Adding Cloudant credentials to the application
Figure 10. Adding Cloudant credentials to the application
Go ahead and re-deploy the application. You will see some new test users and any new users will be added to your database.
**This credential is to connect to the database management system (uses the URL that you added in the cloudantCred variable), and then specifies which database you are going to use:**
// Connect to the database
var cloudant = require("cloudant")(cloudantCred.url);
var mydb = cloudant.db.use("visitor-log");
There are two ways we can store the information in the database. One would be to put the entire visitors data structure in a single database entry (called document in Cloudant). The other is to have a separate document for each visitor name. For this introductory course, we will use the first method. It is less efficient, but it will work for up to 1 MB. The major advantage of this approach is that we can use the application logic developed previously with almost no change. We can continue to keep the visitors data structure as a variable.
The same Cloudant database could be used by multiple applications at the same time. To avoid one application's interference with another, it uses a revision system. Every document has a _rev value with the current revision. When you update a document, you provide the revision you're updating. If it changed from the time you read it, the revision is different causing the update to fail—this requires us to have a variable to hold the current revision.
var dbRev = "";
**This function updates the visitor log on the database.**
var updateVisitors = () => {
The data to update always includes _id, the key, and the actual value. It usually also includes _rev, the revision. The exception is when creating a new entry.
var updateData = {
    "_id": "visitors",
    value: visitors     
};
if (dbRev !== "")
        updateData["_rev"] = dbRev;
With the update hash table ready, we can insert the latest version into the database, using the <database<.insert() function.
mydb.insert(updateData,
    (err, body) => {
If the insertion is successful, the response body includes the new revision value.
if (err === undefined)
    dbRev = body["rev"];
These lines log database failures. The mechanism used for this is explained in later in this article.
            else
                log += "updateVisitors: " + err + "<br>";
        }
    );
};
The next few lines in the code read visitors when the application is started, using the <database>.get() function.
// Read the visitors data structure. 
mydb.get("visitors", (err, body) => {
If we get a 404 error, it means there is no visitors data structure yet in the database. In this case, we create one and call updateVisitors(). This is the one case where the database.insert() function is called without a revision.
// No visitors yet, create it.
if (err !== null && err.statusCode === 404) {
    visitors = {"Test user": {arrived: Date.now().valueOf()}};
    updateVisitors();
} else {
If there is a value, use it and keep the revision for when updateVisitors() needs it.
        visitors = body.value;
        dbRev = body["_rev"];
    }
});
The only function that directly changes visitor information after the application starts is setVisitor(). It needs to call updateVisitors() to save the change in the database.
var setVisitor = (name, values) => {
    visitors[name] = values;
    updateVisitors();       
};

### Time and date representation
There is one additional problem. Because the communication with Cloudant is text based, when writing to Cloudant Date objects are converted to their text representation, a string with the date, time, and time zone. Then, when the information is read back, they are treated as strings. This would be fine if we only wanted to display dates, but we also want the user to see how long each visit was.

To solve this problem, instead of storing a Date object in the visitors data structure and the database, we store the number of milliseconds since the beginning of the epoch (an arbitrary point in time, usually set on UNIX-derived systems to midnight on January 1, 1970, GMT). Storing milliseconds requires a few changes in the program:

First, every place where we get the current date needs to be Date.now().valueOf(). The valueOf() call turns the date object into the number of milliseconds since the beginning of the epoch. For example, in logout():

history.unshift({
    arrived: oldRecord.arrived,
    left: Date.now().valueOf()
});
The functions that display date and time stamps also need to change. To turn the time in milliseconds into a string, we create a new Date object with the time in milliseconds in one function, histEntryToRow():
// Given a history entry (arrived and left times), create a table row 
// with that information
var histEntryToRow = (entry) => {
    return `<tr>
        <td>${new Date(entry.arrived)}</td>
        <td>${new Date(entry.left)}</td>
        <td>${tdiffToString(entry.left-entry.arrived)}</td>
            </tr>`;
 
    // The Date need to be new, otherwise we are just 
    // modifying the same object and all dates in
        // the history table are the same.
};
