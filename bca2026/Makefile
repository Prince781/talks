LATEX ?= pdflatex
TEXFLAGS = -interaction=nonstopmode -halt-on-error -file-line-error
BUILD = build

.PHONY: all clean
all: bca2026.pdf

bca2026.pdf: bca2026.tex assets/ballmer-developers.jpg
	mkdir -p $(BUILD)
	$(LATEX) $(TEXFLAGS) -output-directory=$(BUILD) $<
	$(LATEX) $(TEXFLAGS) -output-directory=$(BUILD) $<
	cp $(BUILD)/bca2026.pdf $@

clean:
	$(RM) $(BUILD)/bca2026.aux $(BUILD)/bca2026.log $(BUILD)/bca2026.nav $(BUILD)/bca2026.out $(BUILD)/bca2026.snm $(BUILD)/bca2026.toc $(BUILD)/bca2026.pdf
