# Spike #59 - Fetching Data from Fitbit Cloud

>*Shane Vincent - 27/03/2019*

## Goals / Deliverables

Find a method of gathering data from Fitbit's Cloud servers. This problem can be broken down into multiple smaller ones:

* How to access Fitbit's API
* How to authenticate with user's access credentials
* How to access user's Fitbit data

## Technologies, Tools and Resources Used

* [Fitbit's API documentation](https://dev.fitbit.com/reference/web-api/quickstart/#quick-start)
* [Community tools to access Fitbit's API with .NET](https://dev.fitbit.com/build/reference/web-api/community-resources/)

## What we found out

Describe what you discovered relating to the outcomes of the spike.  Use screenshots, graphs, code examples etc.  For code examples avoid screenshots and use the code tags.

### How to access Fitbit's API

* Go to https://www.fitbit.com/ and create an account with Fitbit. Verify your email address.
* Go to https://dev.fitbit.com/login and login.
* Register an application with Fitbit:
   *We should register the app as a **server** type, utilizing Authorization Code Grant Flow. This authorization type will allow a lengthy access token and allows access token refresh without re-prompting the user. More information available [here](https://dev.fitbit.com/build/reference/web-api/oauth2/#authorization-code-grant-flow).

The above registration implies that we must already have an app developed that adheres to [Fitbit's terms of service](https://dev.fitbit.com/legal/platform-terms-of-service/) in order to access data from their cloud.

### How to authenticate with user's access credentials

* Our application will use Fitbit's OAuth 2.0 Authorization Code Grant Flow to gain access to user's data.
![image](https://user-images.githubusercontent.com/48175765/55071907-e87cd380-50dd-11e9-9055-324923c7c047.png)

*Our application will have to redirect to Fitbit's authorization page by HTTP GET (https://www.fitbit.com/oauth2/authorize), passing in parameters for:
* Client ID - Fitbit application ID given to our registered app. Type: string
* Response type - 'code' for Authorization Code Grant Flow. Type: string
* Scope - [A space-delimited list of the permissions you are requesting](https://dev.fitbit.com/build/reference/web-api/oauth2/#scope). Type: string
* Redirect Uri - [Where Fitbit should send the user after the user grants or denies consent.](https://dev.fitbit.com/build/reference/web-api/oauth2/#redirect-uris) Type: URI

[Example URL](https://www.fitbit.com/oauth2/authorize?response_type=code&client_id=22942C&redirect_uri=http%3A%2F%2Fexample.com%2Ffitbit_auth&scope=activity%20nutrition%20heartrate%20location%20nutrition%20profile%20settings%20sleep%20social%20weight)

### How to access user's Fitbit data ###
* Accessing a user's data is done via HTTP request with an authorization header attached. This authorization header is made up of the user's access token.

* The following data can be accessed:
   * [Activity ](https://dev.fitbit.com/build/reference/web-api/activity/)
   * [Body & Weight](https://dev.fitbit.com/build/reference/web-api/body/)
   * [Devices](https://dev.fitbit.com/build/reference/web-api/devices/)
   * [Food Logging](https://dev.fitbit.com/build/reference/web-api/food-logging/)
   * [Friends](https://dev.fitbit.com/build/reference/web-api/friends/)
   * [Heart Rate](https://dev.fitbit.com/build/reference/web-api/heart-rate/)
   * [Sleep](https://dev.fitbit.com/build/reference/web-api/sleep/)
   * [Subscriptions](https://dev.fitbit.com/build/reference/web-api/subscriptions/)
   * [User](https://dev.fitbit.com/build/reference/web-api/user/)