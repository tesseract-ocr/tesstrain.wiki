This is work in progress, so please be patient.

The British Library provides [free transcriptions of Arabic handwritten text](https://www.bl.uk/projects/arabic-htr). They already have run [trainings with Transkribus](https://blogs.bl.uk/digital-scholarship/2020/01/using-transkribus-for-arabic-handwritten-text-recognition.html).

That transcriptions can also be used to train Tesseract.

    ls IMG/* | while read i; do base=$(basename "$i" .tif); ocrd workspace add "$i" -G IMG -i "${base}_img" -g "$base" -m image/tiff; done
    ls PAGE/* | while read i; do base=$(basename "$i" .xml); ocrd workspace add "$i" -G PAGE -i "${base}_page" -g "$base" -m application/vnd.prima.page+xml; done

    perl -pi -e 's/imageFilename="/imageFilename="IMG\//' PAGE/*

