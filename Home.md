# Setup and run for local environments:

**SQL:**
You will need a local SQL service instance.
Run file .\SQL\DatabaseTableCreation.sql in test data base to set up tables.

In the .\SmoothieService\local.settings.json file you will need to replace the SqlServer, SqlUser, SqlPassword, and SqlDB with correct values.

**Running**
Prerequisite: Azure function Core Tools
`npm install -g azure-functions-core-tools@3 --unsafe-perm true`

If you are using Visual Studio Code you can open folder .\SmoothieService and .\AuthenticationService in separate instances and press f5.

If you want to run from the command line you can run the following commands in each folder:
`npm install `
`npm run build`
`func extensions install`
`tsc`
`func start`

This it the repo for HighArc coding challenge. It has two repos SmoothieService and AuthenticationService. Both project have a CI/CD pipeline that will automatically update the Azure resource for the given service.

General Notes

None of the infrastructure is automated.

There are not test in the projects or steps in the CI/CD pipelines.

Logging is not hooked up beyond exception logging that is out of the box with Application Insights in Azure.

I did not set up data inject so each function creates its only SQL Data Accessor class.

Notes About the Authentication Service
The Authentication service is not do authentication. It is mostly used to generate the User token that will be used to in calls to the Smoothie Service endpoints.

You can skip using if you like a provide a JSON object in the shape:
{ "id": "<some string>", "fullName": "<some string>" }

API Overview

Unfollow
1

Edit

Jake Bottelberghe
47m ago
Authentication Service

GET https://higharcauthintication.azurewebsites.net/api/Authentication 
It expects a JSON payload:
{ "fullName": "<user name>" }

Returns:

Status 200:
{ "jtw": { "id": "<User Id>", "fullName": "<user name>", "isAdmin": false } }

The jwt value is required on most of the calls to in the Smoothie Service.

Smoothie Service

GET https://smoothieservice.azurewebsites.net/api/GetIngredients 
Gets a list of all the ingredients that can be added to a Smoothie.
No payload is required.
Returns:

Status 200:
A list of Ingredient objects that can be added to a Smoothie.

The items in the list:
{"Id": "<unique id>", "Name":<ingredient name>}

Example:
{"Id": 1, "Name": "Water" }

GET https://smoothieservice.azurewebsites.net/api/GetMeasure 
Gets a list of all the ways to measure an ingredient.
No payload is required.
Returns:

Status 200:
A list of Measurement Unit objects that can be added to a Smoothie.

The items in the list:

{
   "Id": "<unique id>", 
   "FullName":<measure name>, 
   "Abbreviation":"<Abbreviation to display>"
}
Example:
{"Id": 1,"FullName": "Pounds", "Abbreviation": "lb" }

GET [https://smoothieservice.azurewebsites.net/api/GetAllSmoothie/{userId}](https://smoothieservice.azurewebsites.net/api/GetAllSmoothie)
Retrieves all the smoothie names and smoothie ids for a given user
No payload is required.

Returns:

Status 200:
An array of smoothie objects.
Response format:
[
{
"Id": <item id>,
"Name": <unique name pre used smoothies>,
"User": <user id>
}
]
Example:
[
  {
    "Id": 1,
    "Name": "The best smoothie",
    "User": 1
  }
]

GET [https://smoothieservice.azurewebsites.net/api/GetSmoothie/{smoothieId}](https://smoothieservice.azurewebsites.net/api/GetSmoothie/%7BsmoothieId%7D) 
Retrieves a Smoothie from the system, this is not dependent on a user.
No payload is required.
There probably should have some information about the user. But I was thinking that it would be Ok to share and look at other smoothies even if you do not 'own' them.

Returns:

Status 200:
An smoothie object and information about the owner of the smoothie recipe.
Item format:

{
"Id": <item id>,
"Name": <unique name pre used smoothies>
"User": {
   "Id": <unique id>, 
   "fullName": <users name>, 
   "userKey":<users unique id>
},
"Ingredients":[
  {
    "Id": <items id>,
    "Amount": <numerical value>
    "Measure": {
       "Id": <items id>, 
       "FullName":<name of the measure type>, 
       "Abbreviation": <abbreviation for display>
    },
    "Ingredient": {
       "Id":<items id>,
       "Name": <name of the ingredient>
    }
  }
]}
Example:

  "Ingredients": [
    {
      "Id": 7,
      "Smoothie": null,
      "Measure": {
        "Id": 1,
        "FullName": "Pounds",
        "Abbreviation": "LB"
      },
      "Amount": 0.5,
      "Ingredient": {
        "Id": 1,
        "Name": "Stawberry"
      }
    }
  ],
  "Id": 1,
  "Name": "The Cure",
  "User": {
    "Id": 1,
    "FullName": "Magic Johnson",
    "UserKey": "MagicMissle"
  }
}
Returns 404:
If the Smoothie Id does not exists.

POST https://smoothieservice.azurewebsites.net/api/AddIngredient 
Adds a ingredient to the system so that it can be added to Smoothie.
Require to pass the new ingredient name in the JSON body of the request.

Data:
{"ingredient": <Name of ingredient>}

Returns 200:
Will always return and make a copy of the ingredient if it already in the service.

POST https://smoothieservice.azurewebsites.net/api/AddMeasure 
Adds a type of measurement to the system.
Require to pass the new measure name and abbreviation in the JSON body of the request.

Data:
{"fullName": <Name of measure name>, "Abbreviation":<display abbreviation>}

Returns 200:
Will always return and make a copy of the measure if it already in the service.

POST https://smoothieservice.azurewebsites.net/api/CreateSmoothie 
Creates an empty smoothie with a given name for a user.
Requires jwt token from the Authorization service and smoothie name to be passed in the request body.

Data:
{
    "jwt":{
        "id": <user Id value>,
        "fullName": <user full name>
    },
    "smoothie":{
        "Name": <smoothie name>
    }
}
Example
{
    "jwt":{
        "id": "aerwavsdasf",
        "fullName": "Test User"
    },
    "smoothie":{
  "Id": 1,
  "Name": "The Cure",
  "User": {
    "Id": 1,
    "FullName": "Magic Johnson",
    "UserKey": "MagicMissle"
  }
    }
}
Response 200:
Will create a empty Smoothie object that can then be used in the UpdateSmoothie call to add ingredients to.
Note: This object is the same data as GetSmoothie call returns

{
"Id": <item id>,
"Name": <unique name user passed in>
"User": {
   "Id": <unique id>, 
   "fullName": <users name>, 
   "userKey":<users unique id>
},
"Ingredients": <will be an empty list>}
Return 400:
This can happen if User could not retrieved or the Smoothie could not be created.

POST https://smoothieservice.azurewebsites.net/api/DeleteSmoothie 
Will delete a Smoothie a user owns.
Requires a JWT and Smoothie objects in a JSON body.
Note: JWT object is the one from the authentication service
Note: Smoothie object can be gotten from the GetSmoothie or CreateSmoothie endpoints

Data
{
    "jwt":{
        "id": <user Id value>,
        "fullName": <user full name>
    },
    "smoothie":{
      "Id": <item id>,
      "Name": <unique name pre used smoothies>
      "User": {
         "Id": <unique id>, 
         "fullName": <users name>, 
         "userKey":<users unique id>
      }
   }
}
Status 200:
Returns when the Smoothie has been deleted.

Status 400:
When the jwt id and the User.userKey do not match.

POST https://smoothieservice.azurewebsites.net/api/UpdateSmoothie 
This call will replace all the ingredients on a give smoothie with the values passed in.
Requires a JWT and Smoothie object in the JSON body.

Note: JWT object is the one from the authentication service.
Note: Smoothie object can be gotten from the GetSmoothie or CreateSmoothie endpoints.
Note: Valid Measures can be gotten from GetMeasures.
Note: Valid Ingredients can be gotten from GetIngredients.

Data
{
    "jwt":{
        "id": <user Id value>,
        "fullName": <user full name>
    },
    "smoothie":{
        "Id": <item id>,
        "Name": <unique name pre used smoothies>
    "User": {
        "Id": <unique id>, 
        "fullName": <users name>, 
        "userKey":<users unique id>
    },
    "Ingredients":[{
        "Id": <items id>,
        "Amount": <numerical value>
        "Measure": {
            "Id": <items id>, 
            "FullName":<name of the measure type>, 
            "Abbreviation": <abbreviation for display>
        },
        "Ingredient": {
            "Id":<items id>,
            "Name": <name of the ingredient>
        }
    }]}
}

Missing Things

Unfollow
1

Edit

Jake Bottelberghe
Monday
UX
I really wanted to add a simple UX experience but it would take a bit too much time to get it to a state that I would like

Terraform
I created all the Azure resources by hand thus they are not easily maintainable.
I could have exported the AMP templates to be Azure specific to automate creating the environment. But is seem a bit out of scope and a bit side stepping using a cross platform technology.

I also did not create the resources in the best location but in a more 'ease of use'.
There should have been at lest a private VNet for the SQL server and API gateway to route and monitor traffic to the services.

Testing
I have been doing manual testing using the RestClient plug-in and setup a walkthrough but I should have set up test automation. This would have been easy to add into the pipelines and would have made thing a bit nicer.

Data Access Injection.
I do not have any DI container in this project but if I was adding tests I would have had to add it. This would have also made the code a bit cleaner and less boilerplate code.