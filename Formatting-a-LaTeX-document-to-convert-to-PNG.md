If you've checked out the ltxpng GUI, you've probably noticed it enforces a specific preamble and certain formatting commands for any .tex file it creates:

![gui](https://github.com/hkcountryman/latex_to_png/blob/assets/gui.png)

An explanation for each command follows.

```
\documentclass{article}
```
This defines the type of document we'll be making. The Comprehensive TeX Archive Network (CTAN) has a good [record](https://ctan.org/topic/class) of the many document classes available, but article is fine for our purposes.
```
\thispagestyle{empty}
```
This command changes the page style for the current page. This is necessary because ltxpng creates a PDF before turning the contents into a PNG. (It is assumed you won't need more than one page per image.) The empty argument indicates that we don't want page numbers. If we left it out, the contents of the PDF would be whatever math you format at the top of the page as well as a page number all the way at the bottom of the page. Cropping it to contents would make for a huge image with a lot of blank space in the middle and an unwanted page number at the bottom.
```
\usepackage[active, tightpage]{preview}
```
The [preview package](https://ctan.math.illinois.edu/macros/latex/contrib/preview/preview.pdf) allows for extra large PDFs (more space than you would ever need for something being turned into a PNG). Without it, we'd run the risk of math spilling over the margins of a normal page and being unintentionally cropped.
```
% Import packages:
```
This is simply a comment, like anything else that begins with a ```%```. It lets users know they can import packages in the text box that follows (using ```\usepackage{package name here}```). It is vital that this comment not be removed because the program looks for it when parsing existing files in order to reopen them in the GUI (see the [source code](https://github.com/hkcountryman/latex_to_png/blob/5dab3503b26d8218ba80549597d5bd99bc15de68/latex_to_png/file_IO.py#L64)).
```
\begin{document}
```
Now the preamble is over. This tag indicates the beginning of all the stuff that will actually be rendered—namely, your math. This is another critical line that must not be deleted, not only because we can't do much if we never begin our document, but because the program looks for this line while parsing existing files.
```
\begin{preview}
```
This tag is necessary to actually use the preview package.
```
% Enter math mode as desired:
```
Another comment, and once again something that can't be deleted because the program looks for this specific line when parsing existing files.
```
\end{preview}
\end{document}
```
For every ```\begin``` we must have an ```\end```. So don't delete these! The latter is also needed to parse existing files.