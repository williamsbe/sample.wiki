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
<java>
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.TimeZone;
import java.util.Date;
import java.io.*;
import java.net.*;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import javax.net.ssl.HttpsURLConnection;

import org.apache.commons.codec.binary.Base64;

/**
 * Very basic class that demonstrates how to make a Direct Course Launch (DCL) request
 * to the LearningStudio Inbound SSO service for a given user and course section
 */
public class InboundSSO {

        public static void main ( final String [] args ) throws Exception
	{
            // Setup Variables
            String clientString= "<client_string>";
            String systemID = "<system_id>";
            String sharedSecret = "<shared_secret>";
            String loginID = "<login_id>";
            String callNumber = "<call_number>";
            String host = "https://custom.ws.ecollege.com";

            // Get the UTC Date Timestamp
            Date now = new Date();
            DateFormat gmtFormat = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss");
            TimeZone gmtTime = TimeZone.getTimeZone("GMT");
            gmtFormat.setTimeZone(gmtTime);
            String timestamp = gmtFormat.format(now)+ "Z";
            System.out.println( timestamp );

            // Setup the Secret Key; used to generate the MAC
            String algorithmKey = timestamp + sharedSecret;

            // Setup the route and query string portion of the request
            String route = String.format("/sso/%s/tokenurl.rails?u=%s&c=%s", clientString, loginID, callNumber);

            // Generate the MAC
            SecretKeySpec sks = new SecretKeySpec(algorithmKey.getBytes("UTF-8"), "HmacSHA1");
            Mac mac = Mac.getInstance("HmacSHA1");
            mac.init(sks);
            byte[] hashBytes = mac.doFinal(route.getBytes("UTF-8"));

            // Convert the MAC to a Base64 string and remove the new line Base64 always adds
            String hmac = Base64.encodeBase64String(hashBytes);
            hmac = hmac.replaceAll("\r\n", "");
            System.out.println( hmac );

            // Setup the HTTP Request
            URL sso = new URL(host + route);
            HttpsURLConnection httpConn = (HttpsURLConnection)sso.openConnection();            
            httpConn.setRequestMethod("GET");
            httpConn.setRequestProperty("ECLG_SSO-SystemID", systemID);
            httpConn.setRequestProperty("ECLG_SSO-Timestamp", timestamp);
            httpConn.setRequestProperty("ECLG_SSO-MAC", hmac);
            
            // Send the HTTP Request to the LearningStudio Inbound SSO Service
            InputStreamReader reader = new InputStreamReader(httpConn.getInputStream());
            BufferedReader in = new BufferedReader(reader);

            // Get the Response
            String inputLine;
            while ((inputLine = in.readLine()) != null)
                System.out.println(inputLine);
                
            in.close();
            httpConn.disconnect();
        }
}
</java>
</code>

