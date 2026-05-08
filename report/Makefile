MAIN = COMP232

all: $(MAIN).pdf

$(MAIN).pdf: $(MAIN).tex references.bib
	pdflatex $(MAIN).tex
	bibtex $(MAIN)
	pdflatex $(MAIN).tex
	pdflatex $(MAIN).tex

clean:
	del *.aux *.log *.bbl *.blg *.out *.toc *.nav *.snm *.synctex.gz *.dvi *.ps

fullclean: clean
	del $(MAIN).pdf
