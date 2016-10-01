As the [README](https://github.com/prajjwaldimri/Genius.NET/blob/master/README.md) says, Genius.NET is an .NET C# library to access the Genius API.

More importantly Genius.NET is a:
* Tool that lets you access Genius API without caring about implementing REST in C#
* Portable Class Library that is specifically designed using the most common classes that are available across all .NET framework.

> Note: I recommend you properly understand the terms used by Genius in their [API](https://docs.genius.com) before proceeding further.

Still Here? Alright! Let's go with the most basic example first.

## Hello World!

> Note: As you would noticed read on the [Genius Docs](https://docs.genius.com) page that you can only POST [Annotations](https://docs.genius.com/#annotations-h2).

> All POST requests in Genius.NET are handled by the ContentPoster class.

For POSTing an annotation, you would require an [authorization token]() with scope **create_annotation** and an [Annotation Object]()

``` C#
ContentPoster.AuthorizationToken = "<Authorization Token>";
ContentPoster.CreateorUpdateAnnotation(true,"Hello World","https://www.google.com", "execute commands","You may know that you can", "from inside of vim, with a vim command:", title: "Secret of Mana");
```

All the fields in the above method are explained inside the code.