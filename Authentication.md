According to https://docs.genius.com"

> Genius uses the OAuth2 standard for making API calls on behalf of individual users. Requests are authenticated with an Access Token sent in an HTTP header (or as a request parameter if you must).
All interaction with the API must be done over HTTPS.

All the above mentioned requirements are fully implemented in Genius.NET
Below is an code example for getting an Access Token.
All the required properties mentioned in below code can be found at [Genius Client Management Page](http://genius.com/api-clients) 

```C#
Authenticator.ClientId = "<Client ID>";
Authenticator.ClientSecret = "<Client Secret>";
Authenticator.RedirectUri = "<Your redirect URI>";

//Any combination of scopes can be used in an application. For more details on scopes visit: https://docs.genius.com/#/authentication-h1
Authenticator.Scope = "me create_annotation manage_annotation vote";
Authenticator.State = "default_state";
// Creates an Url to navigate the user to
var url = Authenticator.GetAuthenticationUrl();

//Any WebClient available in your environment. The below is just a pseudocode. For more detailed implementation check the UWP Test application included in the project.
 
var code = WebClient.Navigate(url).GetCode();

//Returns the access token
var accessToken = await Authenticator.GetAccessToken(code);```

