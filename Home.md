## Welcome to the _tesstrain_ wiki!

_tesstrain_ (formerly _ocrd-train_) is a collection of scripts and documentation for training of Tesseract with LSTM (supported by Tesseract 4 and newer releases).

Currently it includes a `Makefile` which allows training from real line images with ground truth (text transcriptions).
Such data is available from a number of sources, see https://github.com/cneud/ocr-gt for a list.

Training from synthetic images is supported by training scripts (Shell, Python) which are still part of the [Tesseract code base](https://github.com/tesseract-ocr/tesseract/tree/master/src/training).

### Examples

* Training Fraktur with [Austrian Newspapers](AustrianNewspapers)
* Training Fraktur with [Neue Zürcher Zeitung](NZZ)
* Training Fraktur with [GT4HistOCR](GT4HistOCR)
* Training Fraktur and Handwriting with [German primers](Fibeln)
* Training [Arabic Handwriting](Arabic-Handwriting)
* Training Handwritten Text with [German Konzilsprotokolle](German-Konzilsprotokolle)
