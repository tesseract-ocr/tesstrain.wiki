## Frequently asked questions

Please add training related questions and answers here until they are added to the documentation.

### I get "Failed to load any lstm-specific dictionaries for lang test!!" with my newly trained model

Newly trained models don't include a dictionary unless you add one. So add a dictionary to silence the warning or just ignore it.

### Which tools can be used to generate ground truth for training?

These tools support transcriptions and produce results which can be used for training with _tesstrain_.

#### Small dedicated web applications

* [archiscribe](https://github.com/jbaiter/archiscribe)
* [nashi](https://github.com/andbue/nashi)
* [ocr-gt-tools](https://github.com/UB-Mannheim/ocr-gt-tools)

#### More powerful tools

* [Aletheia](https://www.primaresearch.org/tools/Aletheia)
* [eScriptorium](https://gitlab.inria.fr/scripta/escriptorium)
* [Transkribus](https://readcoop.eu/transkribus/)
