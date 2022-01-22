# Akkadian cuneiform

This work is not complete yet, but you can already use intermediate results.

## Introduction

_Akkadian_ is the language spoken and written in Ancient Mesopotamia, from around 2600 to 600 BCE, and had academic/liturgical use up to 100 AD. It was written using the Cuneiform script. Two most important variants of Akkadian are _Babylonian_ and _Assyrian_. Cuneiform signs have different forms in these two variants, which becomes important below in the training section.

## Data set

The data set was scraped from the website of the [ORACC](http://oracc.museum.upenn.edu/) (Open Richly Annotated Cuneiform Corpus). Only those ORACC projects having texts written in Cuneiform were scraped: [RIBo: Royal Inscriptions of Babylonia online](http://oracc.museum.upenn.edu/ribo), [RINAP: Royal Inscriptions of the Neo-Assyrian Period](http://oracc.museum.upenn.edu/rinap), and [SAAo: State Archives of Assyria Online](http://oracc.museum.upenn.edu/saao).

The scraper was written in Python 3.5 and is uploaded [here](https://gist.github.com/wincentbalin/c650d10e63754eca2a9bb8186ba7f35b). For each scraped document, it opens the popup with cuneiform text, extracts its contents, cleans them up and saves them into text files. Then all the saved text files were simply concatenated to a single file. This file is the Tesseract training text corpus.

## Training

The data set was used for training both Tesseract 3.05 and LSTM-based Tesseract (4 and above).

### Training for legacy Tesseract (3.05)

Training for Tesseract 3 was done using [this Makefile](https://gist.github.com/wincentbalin/9329a6e994852ed477ba30ef4c29e71c). It performs a conventional Tesseract 3 training workflow. The fonts used are _CuneiformNA_, _CuneiformOB_ and _CuneiformComposite_ (all three downloaded [from ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/)), as well as _Segoe UI Historic_ (supplied with current Windows OS). The exposures used ranged from -3 to 3.

Several issues came up during training. First, because Tesseract needs several files besides the corpus file, such as a word list, a list of word bigrams, and suchlike, a utility called `create_dictdata.py`, which creates these files from a text corpus, [was created](https://github.com/wincentbalin/pytesstrain/blob/master/pytesstrain/cli/create_dictdata.py) in Python.

Meanwhile, during conversion of the text corpus to multi-page `.tiff` files, the `text2image` utility crashed repeatedly. The [issue #1781](https://github.com/tesseract-ocr/tesseract/issues/1781) was filed, which resulted in a simple utility `rewrap.py`, which wrapped very long lines that caused the crash.

After a while (`mftraining` running ~1.5 days on a single core of a Core i7 using 12 GB of RAM, because of the large text corpus) the model in the `akk.traineddata` file was ready. It has WER of 13 % and CER of 5.23 %.

To reduce the error rates, the data was tuned using the file `unicharambigs`. To automate find possible character errors, two utilities were created: `collect_ambiguities.py` runs OCR on images created from random samples from the wordlist, collects differences between the original words and the recognised ones, and stores them into a JSON file for further inspection and editing; and `json2unicharambigs.py`, which converts the JSON file to the `unicharambigs` format. Correction of recognition errors using this approach reduced the error rates by a small margin.

All aforementioned utilities, as well as some more, were collected into the Python package [pytesstrain](https://pypi.org/project/pytesstrain/).

### Training for LSTM-based Tesseract (4 and above)

The conversion to the LSTM-based OCR engine happened during the training for Tesseract 3 already. Predictably, this led to the setup for training recognition of Cuneiform for the LSTM-based engine.

The first started with the same text corpus and fonts. The conversion of corpus to `.tiff` and `.tr` files worked without errors. Then, the `lstmtraining` phase led to error rates over 100 %, without any reduction over time.

Asked about this problem, [Shreeshrii](https://github.com/Shreeshrii) created another training setup [here](https://github.com/Shreeshrii/tesstrain-akk). The font _CuneiformNA_ from ORACC was replaced with the font _Akkadian_ by [George Douros](https://dn-works.com/ufas/), which was supplied with OpenSUSE Linux. The LSTM network converged without problems. The resulting model had accuracy of over 95 %.

The analysis of the first setup led to the cause of the error: the font _CuneiformOB_ uses Old Babylonian characters shapes, whereas other three fonts use Neo-Assyrian shapes; hence the training error was caused by unbalanced classes. In the setup of Shreeshrii, the font _Akkadian_, which uses Old Babylonian shapes, replaced one of the Neo-Assyrian fonts, which balanced classes again.

In the third setup ([here](https://github.com/wincentbalin/tesstrain-akk)), which mostly repeated that of Shreeshrii, the list of fonts has been extended:

* _Akkadian_ (Old Babylonian, by [George Douros](https://dn-works.com/ufas/))
* _Assurbanipal_ (Neo-Assyrian, by [Sylvie Vanséveren](https://www.hethport.uni-wuerzburg.de/cuneifont/))
* _Assyrian_ (Neo-Assyrian, by [George Douros](https://dn-works.com/ufas/))
* _CuneiformComposite_ (Neo-Assyrian, from [ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/))
* _CuneiformNA_ (Neo-Assyrian, from [ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/))
* _CuneiformOB_ (Old Babylonian, from [ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/))
* _Santakku_ (Old Babylonian, by [Sylvie Vanséveren](https://www.hethport.uni-wuerzburg.de/cuneifont/))
* _SantakkuM_ (Old Babylonian, by [Sylvie Vanséveren](https://www.hethport.uni-wuerzburg.de/cuneifont/))
* _Segoe UI Historic_ (Neo-Assyrian, from [Microsoft](https://docs.microsoft.com/en-us/typography/font-list/segoe-ui-historic))

The 4:5 proportion of the two classes did not cause any problem. Also, the amount of iterations was increased to 5000000.

The accuracy of the resulting model is over 84 % for _Assurbanipal_, _CuneiformComposite_, _Santakku_ and _SantakkuM_; for the rest of the fonts, the accuracy is over 95 %.

The accuracy of the model created by Shreeshrii with 4 fonts is over 95 % for all fonts.

## Results

The `.zip` archive wih models for legacy Tesseract and LSTM-based Tesseract both in _best_ and in _fast_ variant is available [here](https://github.com/tesseract-ocr/langdata/pull/150#issuecomment-885940792). All models within this archive were trained with 9 fonts.

The models for LSTM-based Tesseract with 4 fonts are available [here](https://github.com/Shreeshrii/tesstrain-akk#traineddata-files).
