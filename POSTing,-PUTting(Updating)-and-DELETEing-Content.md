You can only post, update or delete Annotations (Genius API Limitation)

All these methods are handled by the ContentPoster class.

### Posting Annotation

```C#
Genius.Annotation annotation = ContentPoster.CreateorUpdateAnnotation(true, "**hello**", "http://seejohncode.com/2014/01/27/vim-commands-piping/", "execute commands","You may know that you can", "from inside of vim, with a vim command:", title: "Secret of Mana");
```

### Updating Annotation

```C#
Genius.Annotation annotation = ContentPoster.CreateorUpdateAnnotation(false, "**hello**", "http://seejohncode.com/2014/01/27/vim-commands-piping/", "execute commands","You may know that you can", "from inside of vim, with a vim command:", title: "Secret of Mana");
```
### Deleting Annotation

```C#
ContentPoster.DeleteAnnotation("<annotation-id>");
```