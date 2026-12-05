SHELL=bash

dicts.tsv:
	@if [ ! -e dicts.tsv ]; then \
		echo please create `pwd`dicts.tsv with the following columns 1>&2;\
		echo "  URL FILE_TYPE LANG_CODE LANG_NAME" 1>&2;\
		echo "  with URL       source URL of a web-accessible path, file or archive containing the data" 1>&2;\
		echo "       FILE_TYPE format, i.e., TIAD-TSV or OntoLex-RDF" 1>&2;\
		echo "       LANG_CODE language code according to BCP47, ISO-639-3, or custom BCP47 language codes with private glottolog IDs" 1>&2;\
		echo "       LANG_NAME language name (English)" 1>&2;\
		exit 1;\
	fi;

all: dicts.tsv
