# HTML Agility Pack

The _HTML_ _Agility_ _Pack_ - developed by [ZZZ Projects](https://zzzprojects.com) - is an HTML Parser, that we are using to extract the important data from the website of the student administration Freiberg. Due to the lack of good online documentations about the package, the following paragraphs will include some general information about how the _HTML_ _Agility_ _Pack_ is used.

## General Commands

**Defining an HTML-Document:**
```
  var doc = new HtmlDocument();
```

**Declaring HtmlWeb:**
```
  HtmlWeb web = new HtmlWeb();
```

**Loading a document for a specific URL:**
```
  doc = web.Load("https://exampleurl.com/");
```

