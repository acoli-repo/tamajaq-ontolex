SHELL=bash

# note: this is specific to PanLex!
rdf: tsv
	@for file in `find tsv`; do \
		if [ -f $$file ]; then \
			echo processing $$file 1>&2;\
			tgt=`echo $$file | sed -e s/'\/[^\/]*$$'/'\/'/ -e s/'^tsv'/rdf/`;\
			open="cat ";\
			if echo $$file | egrep -i 'gz$$' > /dev/null; then open="gunzip -c "; fi;\
			if echo $$file | egrep -i 'zip$$' > /dev/null; then open="unzip -c "; fi;\
			echo $$open;\
			ids=`echo $$open $$file | bash -i | cut -f 2 | sed s/'#.*'// | uniq | sort -u | sed -e s/'.*\/'//g | egrep '[0-9]'`;\
			for id in $$ids; do \
				if [ ! -e $$tgt ]; then mkdir -p $$tgt ;fi;\
				cd $$tgt;\
				pfx=`echo $$id | sed s/'^\(..\).*'/'\1'/`; \
				src=https://raw.githubusercontent.com/acoli-repo/acoli-dicts/refs/heads/master/stable/panlex/panlex-20191001-csv-rdf/rdf/$$pfx/$$id/$$id.extracted.rdf.gz;\
				echo $$src '>' $$tgt 1>&2;\
				wget -nc $$src || echo 'error: '$$src' not found, skipping' 1>&2;\
				cd - >& /dev/null;\
				echo 1>&2;\
			done;\
		fi;\
	done

tsv: dicts.tsv
	@url_type_tgt_names=`sed s/'#.*'//g dicts.tsv \
						| egrep . \
						| perl -pe 's/\t/#/g; s/ /_/g;'`; \
	for url_type_tgt_name in $$url_type_tgt_names; do \
		url=`echo $$url_type_tgt_name | cut -f 1 -d '#'`;\
		type=`echo $$url_type_tgt_name | cut -f 2 -d '#'`;\
		tgt=`echo $$url_type_tgt_name | cut -f 3 -d '#'`;\
		path_length=`echo $$url | cut -f 2- -d ":" | perl -pe 's/^\/*//g; s/[^\/]//g;' | wc -c`;\
		if echo $$type | grep -v -i '^TSV' >/dev/null; then \
			echo skipping $$url, we only support PanLex TSV format, right now 1>&2;\
		else \
			if [ -e $$tgt ]; then \
				echo found $$tgt, skipping $$url 1>&2;\
			else \
				echo $$url '>' $$tgt 1>&2;\
				mkdir -p $$tgt;\
				cd $$tgt;\
				wget -nH --cut-dirs $$path_length -r -np -nc $$url;\
				cd - >&/dev/null;\
			fi;\
		fi;\
		echo 1>&2;\
	done

dicts.tsv:
	@if [ ! -e dicts.tsv ]; then \
		echo please create `pwd`dicts.tsv with the following columns 1>&2;\
		echo "  URL FILE_TYPE LANG_CODE LANG_NAME" 1>&2;\
		echo "  with URL       source URL of a web-accessible path, file or archive containing the data. direct download link required" 1>&2;\
		echo "       FILE_TYPE format, i.e., TIAD-TSV or OntoLex-RDF" 1>&2;\
		echo "       TGT_DIR   target directory, should contain language code according to BCP47, ISO-639-3, or custom BCP47 language codes with private glottolog IDs" 1>&2;\
		echo "       LANG_NAME language name (English)" 1>&2;\
		exit 1;\
	fi;

