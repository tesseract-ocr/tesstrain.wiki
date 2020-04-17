This is work in progress, so please be patient.

The British Library provides [free transcriptions of Arabic handwritten text](https://www.bl.uk/projects/arabic-htr). They already have run [trainings with Transkribus](https://blogs.bl.uk/digital-scholarship/2020/01/using-transkribus-for-arabic-handwritten-text-recognition.html).

That transcriptions can also be used to train Tesseract.

    # Remove spaces in filenames (workaround because currently not fully supported by OCR-D).
    for i in IMG/* PAGE/*; do mv -v "$i" "${i/ /}"; done
    for i in IMG/* PAGE/*; do mv -v "$i" "${i/ /}"; done
    perl -pi -e 's/(imageFilename=.*) (.*tif)/$1$2/' PAGE/*
    perl -pi -e 's/(imageFilename=.*) (.*tif)/$1$2/' PAGE/*
    perl -pi -e 's/(filename=.*) (.*tif)/$1$2/' PAGE/*
    perl -pi -e 's/(filename=.*) (.*tif)/$1$2/' PAGE/*

    perl -pi -e 's/imageFilename="/imageFilename="IMG\//' PAGE/*

    # Remove non existing alternative image filenames from PAGE files.
    perl -pi -e 's/.*AlternativeImage.*//' PAGE/*

    ocrd workspace init
    for i in IMG/*; do base=$(basename "$i" .tif); ocrd workspace add "$i" -G IMG -i "${base}_img" -g "$base" -m image/tiff; done
    for i in PAGE/*; do base=$(basename "$i" .xml); ocrd workspace add "$i" -G PAGE -i "${base}_page" -g "$base" -m application/vnd.prima.page+xml; done

    ocrd-olena-binarize -I PAGE -O WOLF,WOLF-IMG -m mets.xml -p <(echo '{"impl":"wolf"}')
    ocrd-cis-ocropy-denoise -I WOLF -O DENOISE,DENOISE-IMG -m mets.xml -p '{"level-of-operation": "line"}'

    ocrd-segment-extract-lines -I DENOISE -O LINES -m mets.xml
