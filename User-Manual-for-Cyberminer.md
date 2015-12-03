##Authors
* Ronaldo Pinheiro (rxp152830)
* Seungtack Baek (sxb085000)
  
##Course
Software Architectural Design (CS 6362), by Professor Lawrence Chung
# How to Use Cyberminer
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/cyberminer/cyberminer_main.png)

##Introduction
Cyberminer uses KWIC to create index on input from keyboard, while provide ability to search for indices created.

## How to Access Cyberminer
Currently, only KWIC is available on <http://www.utdallas.edu/~sxb085000/kwic/MasterControl.html> (because tomcat server on campus is hard to find...).

## What's Required
The user needs the following to access the KWIC system:
* The user must be in UTD network. (VPN works, too)
* The user must have a browser that supports JavaScript (Chrome, Safari, IE and Firefox are tested, but Chrome is recommended. Just because ;)).

## Quick Start
###Create Index
Click on the KWIC button, and it will take you to the KWIC page. On the text area, put url and description in the following format.

```
{url}|{description}
```
where 

```
word = \w+
url = http://{word}.{word}.(edu|com|org|net)
description = {word}( {word})*
```
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/cyberminer/kwic_create.png)

After typing in all indices, click build icon to build index.

![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/cyberminer/kwic_build.png)


###Search for Webpages
Star typing search query on the main screen (as shown below) and click "search" button. Then the search result will be shown as below. Also, note that as you type in the keyword, suggestion will be shown below the search box.
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/cyberminer/cyberminer_search.png)

When you click "search" button, you will see the result page as the following. Note that you can click on the link to navigate to the found page.
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/cyberminer/cyberminer_result.png)


<b>AND/OR/NOT Search</b> 
* AND (case-sensitive): To search for both words, use AND. 
```
e.g.) "software AND architecture" 
returns {"software architecture", "architecture software design"},
but not {"software", "architecture design"}.
```
* OR (case-sensitive): To search for any of the words given, use OR.
```
e.g.) "software OR architecture" 
returns all of {"software architecture", "architecture software design", "software", "architecture design"}.
```
* NOT (case-sensitive): To search all string but ones with the Keyword, use NOT.
```
e.g.) "NOT(software)" 
returns only {"architecture design"},
leaving behind {"software architecture", "architecture software design", "software"}.
```

###Configure Noise Words
* (Definition) Noise Words: are the words that is eliminated in creating the indices (thus eliminated from search).
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/mock/mock_cyberminer_settings.png)
1. First, observe that list of noise words are listed under "Filter" panel.
2. To add any additional noise word, simply type any words into the text area and click "ADD".
 * NOTE: when noise word contains any whitesapce, it will be treated as multiple words and each word will be added separately.
3. To delete existing noise words, click on "delete" button next to each words listed.

## Comment
* KWIC system is implemented with JavaScript. No file or Database is accessed on the back-end.
* (Aforementioned,) KWIC system treats **only** dollar sign ('$') as a newline character. Period ('.') or ("\n") are treated as a part of the line.
* **Terminology**
 * *Character*: is any character you can input via U.S. English keyboard. It includes 
```
[a-zA-Z0-9~!@#$%^&*()-_=+[{]}\|'";:/?,.<>]
```
 * *Word*: means any sequence of *characters* separated by one or more whitespaces. Whitespaces *do* include tabs. In regex, it is defined as 
```
[\s\t]
```
 * *Circularly Shifted Line(s)*: (Also referred to as *circular shift(s)*) is(are) created by repeatedly removing the first word and appending the word to the end until it becomes the original line. Note that during this process, multiple whitespaces are treated as one white spaces. e.g.
```
hi    hello
```
  will create an index of 
```
hi    hello
hello hi
```