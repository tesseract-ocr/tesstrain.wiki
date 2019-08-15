# Training Fraktur from GT4HistOCR

## What is GT4HistOCR?

GT4HistOCR is ground truth for training OCR engines on historical documents in German Fraktur and Early Modern Latin.

Springmann, Uwe, Reul, Christian, Dipper, Stefanie, & Baiter, Johannes. (2018). GT4HistOCR: Ground Truth for training OCR engines on historical documents in German Fraktur and Early Modern Latin (Version 1.0) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.1344132 (see [fulltext](https://arxiv.org/ftp/arxiv/papers/1809/1809.05501.pdf))

## Preparing the data for training

## Training from scratch

Training from scratch was run with 10000, 100000, 300000 and 900000 iterations.

### Result 100000 iterations

    At iteration 49622/100000/100001, Mean rms=0.395%, delta=1.033%, char train=3.344%, word train=9.289%, skip ratio=0%,  wrote checkpoint.
    
    Finished! Error rate = 3.041
    [...]
    real    366m7.096s
    user    646m14.635s
    sys     3m19.165s


