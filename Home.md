#Introduction to OAuth for Twitter 

![Alt text](http://wiki.oauth.net/f/1199123688/oauth_logo_discovery.png) 

OAuth 2.0 is a standard protocol that you must use to secure your app and to validate a user's credentials. A user with a set of valid credentials can send and request information from your app. In addition, users can authorize your app to read and update information on your behalf. For example, when you connect Instagram with Twitter. Twitter can post to Instagram and Instagram can post to Twitter. The exchange of information between the two applications is an example of the OAuth methods available with the Twitter API. 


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

Endpoint


## Parameters

<table markdown="block">
  <thead>
    <tr>
      <th>Name</th>
      <th>Description</th>
      <th>Required</th>
  </tr>
  </thead>
  <tbody>
    <tr>
        <td>force_login</td>
        <td>Forces the user to enter their credentials to ensure the correct users account is authorized.
		<p>And use HTML p (paragraph) tags to create additional paragraphs in cells.</p></td>
        <td>Optional</td>
    </tr>
</tbody>
</table>


## Return Response
Note code sample below does not reflect the method above. 

<code>
/POST /1/statuses/update.json?include_entities=true HTTP/1.1
Accept: */*
Connection: close
User-Agent: OAuth gem v0.4.4
Content-Type: application/x-www-form-urlencoded
Content-Length: 76
Host: api.twitter.com

## Return Response
/status=Hello%20Ladies%20%2b%20Gentlemen%2c%20a%20signed%20OAuth%20request%21
</code>


