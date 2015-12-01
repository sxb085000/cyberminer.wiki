##Authors
* Ronaldo Pinheiro (rxp152830)
* Seungtack Baek (sxb085000)
  
##Course
Software Architectural Design (CS 6362), by Professor Lawrence Chung
# How to Use KWIC
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/kwic/kwic_main.png)

##Introduction
KWIC is a simple index system that receives input via keyboard and create quick index on the input received.

## How to Access KWIC
Simply navigate to <http://www.utdallas.edu/~sxb085000/kwic/MasterControl.html> (or there's a link in our webpage @ <http://utdallas.edu/~sxb085000> and click the link that says **Phase 1 KWIC Program !!**)

## What's Required
The user needs the following to access the KWIC system:
* The user must be in UTD network. (VPN works, too)
* The user must have a browser that supports JavaScript (Chrome, Safari, IE and Firefox are tested, but Chrome is recommended. Just because ;)).

## Quick Start
###Build Indices (for single line)
1. Browse to http://www.utdallas.edu/~sxb085000/kwic/MasterControl.html and you will see the image as above.
2. Type in any line to create *Circular Shift* lines and *Alphabetic Shift*, as below.
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/kwic/kwic_one_line_input.png)
3. Click ![](https://github.com/sxb085000/cyberminer/blob/develop/ui.cyberminer/WebContent/stylesheets/images/index-icon.png) **Build** button to create index. You will see something as following.
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/kwic/kwic_one_line_output.png)
 * On the left pane on the bottom, you should be able to see *circularly shifted* lines. (Note that this will not remove any duplicates. So when you type in "aa aa", this pane will show "aa aa" twice.)
 * On the right pane on the bottom, you should see *alphabetized* lines. It is simply sorted version of what is on the left pane.
4. Done! Now you can generate *Alphabetized, Circularly Shifted* indices for your input!

###Build Indices (for multiple lines)
1. To create indices for more than one lines, simply separate lines by a dollar sign('$'). **NOTE: currently, we do NOT consider a period as an end of line. (it might come in the next release, as we see fit)** Refer to the sample screen below (with dollar sign, '$' highlighted).
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/kwic/kwic_multi_line_input.png)
2. Then, again, to create indices, Click ![](https://github.com/sxb085000/cyberminer/blob/develop/ui.cyberminer/WebContent/stylesheets/images/index-icon.png) **Build** button. Then you will see the following:
![](https://github.com/sxb085000/cyberminer/blob/develop/screenshots/kwic/kwic_multi_line_output.png)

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