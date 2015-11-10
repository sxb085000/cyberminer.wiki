##Authors
* Ronaldo Pinheiro (rxp152830)
* Seungtack Baek (sxb085000)
  
##Course
Software Architectural Design (CS 6362), by Professor Lawrence Chung
# How to Use Cyberminer
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/mock_cyberminer_main.png)

##Introduction
Cyberminer uses KWIC to create index on input from keyboard, while provide ability to search for indices created.

## How to Access Cyberminer
Currently, only KWIC is available on <http://www.utdallas.edu/~sxb085000/kwic/MasterControl.html>.

## What's Required
The user needs the following to access the KWIC system:
* The user must be in UTD network. (VPN works, too)
* The user must have a browser that supports JavaScript (Chrome, Safari, IE and Firefox are tested, but Chrome is recommended. Just because ;)).

## Quick Start
###Search for Webpages
Star typing search query on the main screen (as shown below) and click "search" button. Then the search result will be shown as below.
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/mock_cyberminer_search.png)

* NOTE on search query:
 - Search query can be any sequence of english/numeric characters.
 - AND/OR/NOT search: supported search functions (and their usage) is as following: 
  - AND (case-sensitive): To search for both words, use AND. 
```
e.g.) "software AND architecture" will return {"software architecture", "architecture software design"}, but not {"software", "architecture design"}.
```
  - OR (case-sensitive): To search for any of the words given, use OR. 
###Configure Noise Words (to be eliminated)


###Build Indices (for multiple lines)
1. To create indices for more than one lines, simply separate lines by a dollar sign('$'). **NOTE: currently, we do NOT consider a period as an end of line. (it might come in the next release, as we see fit)** Refer to the sample screen below (with dollar sign, '$' highlighted).
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/kwic_multi_line_input.png)
2. Then, again, to create indices, Click ![](https://github.com/sxb085000/cyberminer/blob/develop/ui.cyberminer/WebContent/stylesheets/images/index-icon.png) **Build** button. Then you will see the following:
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/kwic_multi_line_output.png)

Yes, you are now an expert user on KWIC.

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