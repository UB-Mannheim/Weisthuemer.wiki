### Preparing the data for training


Five pages were transcribed per volume, so that a total of 35 transcribed pages are available. 
Four pages per volume are used for training, one page per volume is set aside for validation.
In total 28 pages are used for training and 7 pages for validation.

Clone Tesstrain into the directory where the training data is already stored.
Alternatively the groundtruth files could be copied into the Tesstrain directory where tesstrain is already installed.

Create a new subfolder in the "Files" folder with a name ending with "-ground-thruth".

```js
$ git clone https://github.com/tesseract-ocr/tesstrain.git
$ cd Files 
$ mkdir $NAME$-ground-truth
```

Cut out the individual lines from the PAGE XML files and save them in the new folder together with the corresponding text content.

```js
$ for xml in *.xml; do echo $xml wird bearbeitet; python ~/ocrd_all/format-converters/page2img.py --text --out-dir $NAME-ground-truth --page-version 2019-07-15 $xml; done
```

Insert ".gt." in the name of all text files.

```js
$ cd Fibel-ground-truth 
$ for txt in $(find * -name "*.txt"); do mv -v $txt ${txt/.txt/.gt.txt}; done
```

Download a suitable model from the browser to use for fine-tuning. 
If it is a model created with tesstrain, it must belong to the category "best", because "fast" is not suitable for fine-tuning due to its data structure.

```js
$ wget https://github.com/tesseract-ocr/tessdata/blob/master/script/Fraktur.traineddata
$ cp Fraktur.traineddata ~/ocrd_all/tesseract/tessdata
```

### Training  

```js
$ make -r training START_MODEL=Fraktur TESSDATA=~/ocrd_all/tesseract/tessdata MAX_ITERATIONS=5000000 MODEL_NAME=$NAME$
```

Convert the output of the training process to reusable traineddata models

```js
make -r traineddata MODEL_NAME=$NAME$
```


Add the new model in the language directory of Tesseract

```js
cp -v WT.traineddata  $VIRTUAL_ENV/share/tessdata
tesseract --list-langs
```

### Validation

The pages retained for validation are now recognized by Tesseract using the new model.

```js
tesseract -l $MODEL-NAME$ $FILE-NAME$ alto 
```

Use dinglehopper to compare the OCR results of the new model with Groundtruth.

```js
dinglehopper $FILE-NAME$.gt.xml $FILE-NAME$.xml
```