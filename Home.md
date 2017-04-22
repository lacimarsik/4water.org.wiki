# 4water.org developer wiki

## How to
- [Developer guide](https://bitbucket.org/lacimarsik/4water/wiki/Developer%20guide)
- [Multisite](https://bitbucket.org/lacimarsik/4water/wiki/Multisite)
- [Multilanguage](https://bitbucket.org/lacimarsik/4water/wiki/Multilanguage)
- [Using 4waterdev.org virtual host on localhost (Linux)](https://bitbucket.org/lacimarsik/4water/wiki/Using%204waterdev.org%20virtual%20host%20on%20localhost%20(Linux))

## Wiki manual (from BitBucket)

This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax.

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

```
$ git clone https://lacimarsik@bitbucket.org/lacimarsik/4water.git/wiki
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

## Syntax highlighting


You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://pygments.org/


Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/


Have fun!
