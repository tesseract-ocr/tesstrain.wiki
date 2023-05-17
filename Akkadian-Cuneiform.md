## Introduction

_Akkadian_ is the language spoken and written in Ancient Mesopotamia, from around 2600 to 600 BCE, and had academic/liturgical use up to 100 AD. It was written using the Cuneiform script. Two most important variants of Akkadian are _Babylonian_ and _Assyrian_. Cuneiform signs have different forms in these two variants, which becomes important below in the training section.

## Data set

The data set was scraped from the website of the [ORACC](http://oracc.museum.upenn.edu/) (Open Richly Annotated Cuneiform Corpus). Only those ORACC projects having texts written in Cuneiform were scraped: [RIBo: Royal Inscriptions of Babylonia online](http://oracc.museum.upenn.edu/ribo), [RINAP: Royal Inscriptions of the Neo-Assyrian Period](http://oracc.museum.upenn.edu/rinap), and [SAAo: State Archives of Assyria Online](http://oracc.museum.upenn.edu/saao).

The scraper was written in Python 3.5 and is uploaded [here](https://gist.github.com/wincentbalin/c650d10e63754eca2a9bb8186ba7f35b). For each scraped document, it opens the popup with cuneiform text, extracts its contents, cleans them up and saves them into text files. Then all the saved text files were simply concatenated to a single file. This file is the Tesseract training [text corpus](https://github.com/tesseract-ocr/langdata_lstm/blob/main/akk/akk.training_text).

Text corpus was then processed with the `create_dictdata` tool from the [`pytesstrain`](https://pypi.org/project/pytesstrain/) package, which created additional files needed for training a Tesseract model. These training files were added both to the LSTM-based language data repository ([here](https://github.com/tesseract-ocr/langdata_lstm/tree/main/akk)) and to the legacy language data repository ([here](https://github.com/tesseract-ocr/langdata/tree/main/akk)).

## Training

The data set was used for training Tesseract models for Akkadian language. Below you can read about training the LSTM-based Tesseract model and then, for the sake of completeness, about training the legacy Tesseract model.

### Training LSTM-based Tesseract (4 and above) model

> This setup was first created by [Shreeshrii](https://github.com/Shreeshrii) [here](https://github.com/Shreeshrii/tesstrain-akk) and updated by the author [here](https://github.com/wincentbalin/tesstrain-akk).

The training runs on the **Ubuntu 22.04**, or any other Linux distribution with Tesseract 4 or above.

First, update the package database and install the required packages (replace `vim` with your favourite editor):

```shell
apt update
apt install -y tesseract-ocr git vim bc python3-pip python3-venv
```

Then, check out the language data and the training repository:

```shell
git clone https://github.com/wincentbalin/tesstrain-akk
cd tesstrain-akk
# Get a cup of tea after executing the next line
git clone https://github.com/tesseract-ocr/langdata_lstm
```

Create Python virtual environment, activate it and install required packages:

```shell
python3 -m venv venv
. ./venv/bin/activate
pip3 install kraken pytesstrain
```

Add ISRI Analytic Tools for OCR Evaluation with UTF-8 support:

```shell
apt install -y build-essential libutf8proc-dev
git clone https://github.com/eddieantonio/ocreval
cd ocreval
make
make install
cd ..
```

Then install the ocrevalUAtion tool:

```shell
apt install -y wget default-jre
mkdir ~/ocrevaluation
wget -O ~/ocrevaluation/ocrevaluation.jar https://github.com/impactcentre/ocrevalUAtion/releases/download/v1.3.4/ocrevalUAtion-1.3.4-jar-with-dependencies.jar
```

Now, install the fonts — just copy the `*.[ot]tf` from the following list to `/usr/share/fonts`:

* _Akkadian_ (Old Babylonian, by [George Douros](https://dn-works.com/ufas/))
* _Assurbanipal_ (Neo-Assyrian, by [Sylvie Vanséveren](https://www.hethport.uni-wuerzburg.de/cuneifont/))
* _Assyrian_ (Neo-Assyrian, by [George Douros](https://dn-works.com/ufas/))
* _CuneiformComposite_ (Neo-Assyrian, from [ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/))
* _CuneiformNA_ (Neo-Assyrian, from [ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/))
* _CuneiformOB_ (Old Babylonian, from [ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/))
* _Santakku_ (Old Babylonian, by [Sylvie Vanséveren](https://www.hethport.uni-wuerzburg.de/cuneifont/))
* _SantakkuM_ (Old Babylonian, by [Sylvie Vanséveren](https://www.hethport.uni-wuerzburg.de/cuneifont/))
* _Segoe UI Historic_ (Neo-Assyrian, from [Microsoft](https://docs.microsoft.com/en-us/typography/font-list/segoe-ui-historic))

List the real font names and, if needed, update the font list (you can use any installed editor instead of `vim`):

```shell
text2image --fonts_dir /usr/share/fonts --list_available_fonts
vim akk.fontslist.txt
```

Copy the language data for Akkadian:

```shell
cp -a langdata_lstm/akk langdata
```

If needed, adjust Tesseract configuration by adding the file `akk.config` to the language data:

```shell
cp akk.config langdata
```

> To adjust the iteration count, go to the last line in the script `trainlayer.sh`, which starts with `MAX_ITERATIONS=`, and change the value.

Then execute the scripts of [Shreeshrii](https://github.com/Shreeshrii):

```shell
# Prepare training data
bash txt2img.sh | tee txt2img.log
bash img2lstmf.sh | tee img2lstmf.log
# Perform training
bash trainlayer.sh | tee trainlayer.log
# Evaluate results
bash checkpointeval.sh | tee reports/checkpointeval.txt
```

The models are created from checkpoint files while training and are copied to the directories `data/akk/tessdata_best` and `data/akk/tessdata_fast`. Study the evaluation results in the file `reports/checkpointeval-summary.txt` (more information in the file `reports/checkpointeval.txt`) and choose the most suitable model for your needs.

### Training for legacy Tesseract (3.05)

Training for Tesseract 3 was done using [this Makefile](https://gist.github.com/wincentbalin/9329a6e994852ed477ba30ef4c29e71c). It performs a conventional Tesseract 3 training workflow. The fonts used are _CuneiformNA_, _CuneiformOB_ and _CuneiformComposite_ (all three downloaded [from ORACC](http://oracc.museum.upenn.edu/doc/help/visitingoracc/fonts/)), as well as _Segoe UI Historic_ (supplied with current Windows OS). The exposures used ranged from -3 to 3.

The training runs on the **Ubuntu 16.04**, or any other Linux distribution with Tesseract 3.04 or 3.05.

First, update the package database and install the required packages (replace `vim` with your favourite editor):

```shell
apt update
apt install -y tesseract-ocr git vim wget python3-pip python3-venv
```

Create Python virtual environment, activate it and install required packages (package versions are adjusted for Ubuntu 16.04, because of Python 3.5):

```shell
python3 -m venv venv
. ./venv/bin/activate
pip3 install wheel
pip3 install Pillow==7.2 pytesseract==0.3.6 pytesstrain
```

To be able to calculate additional font metrics, install Nick White's tools:

```shell
apt install -y libpango1.0-dev
git clone http://ancientgreekocr.org/grctraining.git
cd grctraining
make tools/addmetrics tools/xheight
cp tools/addmetrics tools/xheight /usr/local/bin
cd ..
```

Add fonts like described in the previous section and, additionally, list their names:

```shell
text2image --fonts_dir /usr/share/fonts --list_available_fonts
```

Get the `Makefile`:

```shell
wget https://gist.githubusercontent.com/wincentbalin/9329a6e994852ed477ba30ef4c29e71c/raw/0d2a8a76eea42698ede299406accca8b361c00fe/Makefile
```

Clone language data:

```shell
git clone https://github.com/tesseract-ocr/langdata.git ../langdata
```

> To change the fonts to train with, edit the variables `FONTS` and `FONTSJOINED` (the latter one is needed only because `make` does not process values with spaces correctly). Add complementing font rules at the bottom of the `Makefile`.

> To change the training corpus, edit the variable `CORPUS` or set it in the command line (i.e. `make CORPUS=another_textfile.txt`).

Run `make` or, to utilise 4 processors, `make -j 4`.

The training lasts ~1.5 days with supplied training text and 4 fonts. The resulting file is `akk.traineddata` in the current directory.

## Results

The `.zip` archive with models for legacy Tesseract and LSTM-based Tesseract both in _best_ and in _fast_ variant is available [here](https://github.com/tesseract-ocr/langdata/pull/150#issuecomment-885940792). All models within this archive were trained with 9 fonts.

The models for LSTM-based Tesseract with 4 fonts are available [here](https://github.com/Shreeshrii/tesstrain-akk#traineddata-files).
