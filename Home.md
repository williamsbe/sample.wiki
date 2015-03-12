#Introduction to OAuth for Twitter 

OAuth 2.0 is a standard protocol that you must use to secure your app and to validate your users credentials. A user with a set of valid credentials can read, create, update, and delete data from your app. In addition, users can authorize your application to read and update information on your behalf. For example, when you connect Instagram with Twitter. Twitter can post to Instagram and Instagram can post to Twitter. The exchange of information between the two applications is an example of the OAuth methods available with the Twitter API. 


In this article, we examine both methods that lets users share information with your applications. 
 

## Authenitcation Methods

In this section, we will discuss the following methods, found on https://dev.twitter.com/oauth. 


1. Application Only - Requires the user to enter their credentials to access personal information
2. Application Only - Your app must request authorization from the user to read data from their profile


| Method | Description | Endpoint
| :------------ | :------------------------------------- | : -----------------------------------
|Application Only| Use this method when the user needs to verify their credentials to access information related to their account. |'GET oauth/authenticate'
|Three Legged	| This method requires the user to authorize your app to | 'GET oauth/authorize'
|`PUT`	| Updates the... 
|`DELETE`	| Deletes the... 

## End Points {#apiroutes}
List supported routes for the endpoint - such as

<code>
/oauth/authenticate
/oauth/authorize
</code>



### Authorize {#authorize}

Send a GET request to request user authorization. This GET request sends a submits a OAuth token. The table below displays the parameters available for this method: 

| Name | Description	| Required? | Valid Values 
|:------------- | :------------	|:------------- |:-------------
|`force login`	| The	user must provide credentials to access their account information| No
|`{courseId}`	| Add as many rows as needed.||| 
|`{others}`	| Description || If you need to create more complex tables with multiple lines in the cells, use HTML example table provided next, and delete this markdown table.





###Query Strings {#querystrings} 

<!-- Use default text below as a starting point. You may also want to link back to the Query String information you provide in your General Info section if this is repetitive. If your API does not support any query strings, delete this section and subsections. -->

Optionally, you can filter or refine response data using query strings. Use Query strings singly or combined (for "AND" processing). To use a query string, append a question mark ( ? ) to the resource, followed by the query string. To use multiple query strings, separate them with an ampersand ( & ).

####Query String Parameters {#querystringparameters}

| Query String	| Description	|Valid Values 
|:------------- | :------------	|:-------------
|`showActualSyntax`	| Description	| Include valid values for the query 
|`showActualSyntax`	| Description | Add as many rows as needed.
|`showActualSyntax`	| Description | If you need to create more complex tables with multiple lines in the cells, use HTML example table provided next, and delete this markdown table.




## Response HTTP Codes {#responsehttpcodes}

Either link to the Status Codes and Troubleshooting page you created in your General Info section, which lists the response codes for all endpoints in your API, or provide specific status codes for this endpoint here. Add more rows or columns if necessary. Delete any empty rows and columns.

| HTTP Status Code and Message	| Description	| Solution, If Error
|:------------------------------|:----------------------|:-------------------
| `200 OK`	| Request successful | Explain cause or reason for error, and what to do to fix it
| `400 Bad Request`	| Request had incorrect syntax (badly formed) or was missing a required field during a `POST` or `PUT`. |
| `add rows`	| and descriptions as needed |


## Examples {#examples}

Add as many examples as needed (at least one for each CRUD function).

### Example 1 {#example1}

#### Request
<code>
Request code block
</code>

#### Response
<code>
Response code block
</code>