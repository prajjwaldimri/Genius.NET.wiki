All the GET requests in Genius.NET are managed by the **ContentRetriever** class. All the [resources](https://docs.genius.com/#resources-h1) available from Genius API can be retrieved by Genius.NET

You should set the authorization token as shown below before sending any request to Genius API.

```C#
ContentRetriever.AuthorizationToken = "<Authorization Token>";
```

You can also set the text-format. It is default to DOM.
```C#
ContentRetriever.TextFormat = "<text-format>";
```

### Getting Annotation
```C#
Genius.Annotation annotation = ContentRetriever.GetAnnotationbyId("<annotation-id>");
```

### Getting Referent
```C#
List<Genius.Referent> referents = ContentRetriever.GetReferentsbySongId("<song-id>, <optional: createdbyUserId>");
```

```C#
List<Genius.Referent> referents = ContentRetriever.GetReferentsbyWebPageId("<web-page-Id>, <optional: createdbyUserId>");

### Getting Song
```C#
Genius.Song song = ContentRetriever.GetSongbyId("<song-id>");
```

```C#
List<Genius.Song> songs = ContentRetriever.GetSongsbyArtist("<artist-id>");
```

### Getting Artist
```C#
Genius.Artist artist = ContentRetriever.GetArtistbyId("<artist-id>");
```

### Getting Web Page
```C#
Genius.WebPage webpage = ContentRetriever.GetWebPagebyUrl("<raw-annotable-url",<optional: canonicalUrl>, <optional: ogUrl>");
```

### Getting Account Information
```C#
Genius.User user = ContentRetriever.GetAccountInfo();
```

