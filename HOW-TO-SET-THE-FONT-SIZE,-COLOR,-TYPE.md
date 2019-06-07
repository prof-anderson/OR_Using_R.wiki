PER CHAPTER

You have to set the desired format in your YAML section of your .Rmd file. 

```
---
title: 'Chapter 3: More LP Models'
header-includes:
\captionsetup[table]{labelformat=empty}
\captionsetup[figure]{labelformat=""}
sansfont: Calibri Light       # select the main type of font
mainfont: Calibri Light       # select the font inside chunks
monofont: Times New Roman     #It will select the same type of font for the entire doc (if u select this one, no need the previous) 
output:
  tufte::tufte_handout:
    citation_package: natbib
    latex_engine: xelatex            --- This is the engine that convert Latex to pdf

```


ENTIRE BOOK

In this case, we have to modify the file _ouput.yml (it is located in the folder where we have our .Rmd project).
But the syntax is the same, the difference is that any change in this file affects the entire book.
