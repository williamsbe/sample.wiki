#Introduction to OAuth for Twitter 

OAuth 2.0 is a standard protocol that you must use to secure your app and to validate your users credentials. A user with a set of valid credentials can read, create, update, and delete data from your app. In addition, users can authorize your application to read and update information on your behalf. For example, when you connect Instagram with Twitter. Twitter can post to Instagram and Instagram can post to Twitter. The exchange of information between the two applications is an example of the OAuth methods available with the Twitter API. 


In this article, we examine both methods that lets users share information with your applications. 
 

## Authentication Methods

In this section, we will discuss the following methods, found on https://dev.twitter.com/oauth. 


1. Application User Authentication - Requires the user to enter their credentials to access personal information
2. Application Only - Your app must request authorization from the user to read data from their profile



## Application User Authentication 

You can use the Application user authentication method to authorize the user to do the following: 

- View data
- Delete data
- Create data
- Update data


<table markdown="block"><!--- Use HTML to create more complex tables. Note that markdown syntax has been enable in the table for convenience. If you prefer to use straight HTML, delete the markdown=" " attributes in the HTML tags below. Alternately, add the markdown="1" attribute if you want to enable markdown in a specific HTML tag. --->
  <thead>
    <tr>
      <th>Name</th>
      <th>Description</th>
      <th>Data Type</th>
      <th>Valid Values</th>
  </tr>
  </thead>
  <tbody>
    <tr>
        <td>`{userId}`</td>
        <td>Pearson user ID.
		<p>And use HTML p (paragraph) tags to create additional paragraphs in cells.</p></td>
        <td></td>
        <td>If multiple valid values, create a list, like this one:
           <ul>
             <li  markdown="1">`value 1` - Returns truncated URL.</li>
             <li  markdown="1">`value 1` - Returns full URL.</li>
           </ul></td>
    </tr>
    <tr>
        <td>`{courseId}`</td>
        <td>Pearson course ID.</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>`{others}`</td>
        <td>Add as **many** rows as needed.</td>
        <td></td>
        <td></td>
    </tr>
</tbody>
</table>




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