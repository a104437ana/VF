# raft-verification
## Code
How to open source files in why3:
```
why3 ide <leaderElect.mlw> -L .
```
("-L ." is necessary to enable importing external modules from within the file)

## Report 
```
cd report
```
```
pdflatex report.tex; pdflatex report.tex; pdflatex report.tex;
```

## Second Presentation
```
cd presentations/second/
```
```
pdflatex second_presentation.tex; pdflatex second_presentation.tex; pdflatex second_presentation.tex;
``` 
(Running pdflatex multiple times is necessary to resolve references and ensure the document is properly formatted.)
