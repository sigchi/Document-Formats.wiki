### Organizing Citations in LaTeX

By default, LaTeX orders bibliographic citations in the order in which they are typed in source (e.g., [3, 1, 2]). 
The `cite` package (<https://www.ctan.org/pkg/cite>) provides some functionality to put them in numerical order (e.g., [1, 2, 3], no matter the order specified). 
Simply add `\usepackage{cite}[nocondense]` to the start of your source document.
(If you leave off the `[nocondense]` argument, three or more consecutive citation numbers will be condensed together (e.g., [1–3]). 
This is likely fine for the standard template, but the Extended Abstracts format makes citation numbers into clickable hyperlinks.)