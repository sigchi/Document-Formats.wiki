# Tips & Tricks

## Organizing Citations in LaTeX

By default, LaTeX orders bibliographic citations in the order in which they are typed in source. 
The `cite` package (<https://www.ctan.org/pkg/cite>) provides some functionality to put them in numerical order. 
Simply add `\usepackage{cite}[nocondense]` to the start of your source document.
(If you leave off the `[nocondense]` argument, three or more consecutive citation numbers will be condensed together. 
This is likely fine for the standard template, but the Extended Abstracts format makes citation numbers into clickable hyperlinks.)