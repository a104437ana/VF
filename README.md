# raft-verification

```
cd presentations/first/
```
```
pdflatex first_presentation.tex; pdflatex first_presentation.tex; pdflatex first_presentation.tex;
```
(Running pdflatex multiple times is necessary to resolve references and ensure the document is properly formatted.)

How to open source files in why3:
```
why3 ide <leaderElect.mlw> -L .
```
("-L ." is necessary to enable importing external modules from within the file)

