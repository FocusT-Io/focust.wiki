\documentclass{article}

\usepackage{markdown}
\usepackage{tcolorbox}
\usepackage{etoolbox}

\pretocmd{\markdown}{\begin{tcolorbox}}{}{}
\def\endmarkdown{\end{tcolorbox}}

\usepackage{lipsum}

\begin{document}

\lipsum[1]

%\begin{tcolorbox}
\begin{markdown}
This is now inside Markdown

## Here is a Markdown list
+ Create a list by starting a line with `+`, `-`, or `*`
+ Sub-lists are made by indenting 2 spaces:
  - Marker character change forces new list start:
    * Ac tristique libero volutpat at
    + Facilisis in pretium nisl aliquet
    - Nulla volutpat aliquam velit
+ Very easy!

## Here are some Markdown blockquotes
> Blockquotes can also be nested...
>> ...by using additional greater-than signs right next to each other...
> > > ...or with spaces between arrows.][1]][1]


\end{markdown}
%\end{tcolorbox}

This is now outside of Markdown
\begin{itemize}
    \item Item 1
    \item Item 2
    \item Item 3
\end{itemize}
\end{document}


Currently in our system an employee (that is bound_user table in the DB) can have the following attendance statuses:  
 1. <span style="background-color:green">Mrs. Robinson</span> offline light grey (RGB[194,191,187], #C2BFBB)
 2. clocked-out  (code is equal to 2)  
 3. clocked-in but in break (code is equal to 3) 