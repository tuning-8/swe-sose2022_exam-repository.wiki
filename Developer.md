# HTML Agility Pack for C#

The _HTML_ _Agility_ _Pack_ - developed by [ZZZ Projects](https://zzzprojects.com) - is an HTML Parser, that we are using to extract the important data from the website of the student administration Freiberg. In order to collect all the information needed for the coding-process, the following paragraphs include parts of the documentation on the [HTML Agility Pack Website](https://html-agility-pack.net/documentation), as well as extra information that is needed to work with the _HTML_ _Agility_ _Pack_.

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

## Specific Commands

### SelectNodes() Method
Selects a list of nodes matching the HtmlAgilityPack.HtmlNode.XPath expression.

**Parameter:** 
xpath: The XPath expression.

**Returns:** 
An HtmlAgilityPack.HtmlNodeCollection containing a collection of nodes matching the HtmlAgilityPack.HtmlNode.XPath query, or null if no node matched the XPath expression.

**Examples:**

```
using System;
using System.Xml;
using System.Linq;
using HtmlAgilityPack;
					
public class Program
{
	public static void Main()
	{
	 var html = 
	 @"<TD class=texte width=""50%"">
		<DIV align=right>Name :<B> </B></DIV>
	 </TD>
	 <TD width=""50%"">
    		<INPUT class=box value=John maxLength=16 size=16 name=user_name>
    		<INPUT class=box value=Tony maxLength=16 size=16 name=user_name>
    		<INPUT class=box value=Jams maxLength=16 size=16 name=user_name>
	 </TD>
	 <TR vAlign=center>";

     	 var htmlDoc = new HtmlDocument();
     	 htmlDoc.LoadHtml(html);

         var htmlNodes = htmlDoc.DocumentNode.SelectNodes("//td/input");
		
	 foreach (var node in htmlNodes)
	 {
	         Console.WriteLine(node.Attributes["value"].Value);
	 }
	}
}
```
```
Console Output: John
                Tony
                Jams
```

### SelectSingleNode()-Method
Selects first HtmlNode matching the HtmlAgilityPack.HtmlNode.XPath expression.

**Parameter:**
xpath: The XPath expression. May not be null.

**Returns:**
The first HtmlAgilityPack.HtmlNode that matches the XPath query or a null reference if no matching node was found.

**Examples:**

```
using System;
using System.Xml;
using HtmlAgilityPack;
					
public class Program
{
	public static void Main()
	{
	var html = 
	@"<TD class=texte width=""50%"">
		<DIV align=right>Name :<B> </B></DIV>
	</TD>
	<TD width=""50%"">
    		<INPUT class=box value=John maxLength=16 size=16 name=user_name>
    		<INPUT class=box value=Tony maxLength=16 size=16 name=user_name>
    		<INPUT class=box value=Jams maxLength=16 size=16 name=user_name>
	</TD>
	<TR vAlign=center>";

     	var htmlDoc = new HtmlDocument();
     	htmlDoc.LoadHtml(html);

        string name = htmlDoc.DocumentNode.SelectSingleNode("//td/input").Attributes["value"].Value;
		
        Console.WriteLine(name);
	}
}
```

```
Console Output: John
```







