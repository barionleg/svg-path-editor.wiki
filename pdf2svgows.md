[Welcome to the pdf2svgows wiki!](https://github.com/barionleg/pdf2svgows/wiki/Hom)

webtool

https://tools.pdf24.org/en/pdf-to-svg#s=1787323516873

<img width="669" height="419" alt="image" src="https://github.com/user-attachments/assets/f607eafe-c607-48f2-8d7a-c0b42e8ba664" />


win11 succseed by this way:

```
.\pdf2svg.exe input.pdf  output.svg

```

![image](https://github.com/user-attachments/assets/451a0ae1-b660-49be-9947-9d9cf07992ec)

___

on the blog turtorial

```
pdf2svg <input.pdf> <output.svg> [<page no of pdf or "all">]

```


online tool if something: https://tools.pdf24.org/en/pdf-to-svg


# pdf2svg-windows
Compilation of pdf2SVG for windows

This repository provides windows version of pdf2svg tools provided in https://github.com/db9052/pdf2svg.

This version is compiled as described in http://www.cityinthesky.co.uk/opensource/pdf2svg/.

The platform used to do the cross compilation in a vanilla fedora 22 beta version to have latest version of poppler and cairo librairies. Version build from released version will be coming soon.

To cross compile for Windows under Linux, simply install the relevant cross-compiler packages (for Fedora this is mingw32-cairo and mingw32-poppler and their dependencies) and then replace “./configure” in the compilation instructions above with “mingw32-configure” or “mingw64-configure”.

Note : This build is provided AS IS and JALIOS SA will not do any support about that. 


Despite our efforts to recompile this program, it is still unstable (crashing with some files). We finally solved the problem by using a bash script (available at https://community.jalios.com/pdf2svg ) that iterates (each page) on "pdftocairo.exe" (from http://blog.alivate.com.au/poppler-windows/ ). No more that blog so here are what they talk about:

# [READ BLOg content](https://github.com/barionleg/pdf2svgows/blob/master/blog.md)

C++ dll exe MSVC PDF PDF to Image PDF to SVG PDF to Text PDFToCairo PDFToHTML PDFToText PDFToXML Poppler Win32 Windows

lokally: L:\Clones_github\Cuneiform_Enmerkar\Zh\Pdf2

https://github.com/barionleg/pdf2svgows/releases/tag/v0.0

![image](https://github.com/user-attachments/assets/ab8176bc-ad15-45d4-9156-09fa5718e3f7)
