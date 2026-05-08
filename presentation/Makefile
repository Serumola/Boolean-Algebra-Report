MAIN = presentation-slides

all: $(MAIN).pdf

$(MAIN).pdf: $(MAIN).tex
	pdflatex $(MAIN).tex
	pdflatex $(MAIN).tex

clean:
	del *.aux *.log *.bbl *.blg *.out *.toc *.nav *.snm *.synctex.gz *.dvi *.ps

fullclean: clean
	del $(MAIN).pdf
