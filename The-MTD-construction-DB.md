The MTD construction DB is under the responsibility of giovanni.organtini@roma1.infn.it. It is part of the CMS construction DB managed centrally. The structure of the DB is common to all subdetectors. At the time of writing (February 2021) we are still using a test DB instance.

The DB operations allows users to [browse](#browsing-data) or [provide](#providing-data) data, depending on their role. 

## Browsing data
The DB content can be browsed using the DCA web interface (a general purpose tool for the CMS detector DB). At least for the moment, data can only be accessed from within the CERN network. If you are outside the CERN network you need to setup a proxy as described, e.g., here: https://security.web.cern.ch/recommendations/en/ssh_browsing.shtml

Once you are able to access CERN's internal pages, you can point your browser to https://cmsdcadev.cern.ch/, choosing the MTD tab. Clicking on Construction you should see something like that:

[[https://github.com/CMSROMA/MTDDB/blob/main/images/DCAmain.png|alt=DCAMain]]
The list of parts in the DB is shown clicking on "Parts" in the left menu:

[[https://github.com/CMSROMA/MTDDB/blob/main/images/DCAParts.png|alt=DCAParts]]
Details on a part can be obtained clicking on the eye-shaped icon

[[https://github.com/CMSROMA/MTDDB/blob/main/images/DCAPartBrowser.png|alt=DCAPartBrowser]]
The system is not so fast, so, please, be patient. The plan is to use this interface to manage shipping and reception of goods, as well as to provide construction data and monitor the construction progress.

## Providing data
At the moment only _part registration_ has been developed. In particular for crystal matrices.

Upon arrival, operators open the box and attach a barcode to each matrix. The barcode position defines the orientation of the matrix. Part registration consists in generating an XML file and copying it to the ``db-loader`` machine at CERN. The generation of the XML file is done via the [registerMatrixBatch.py](../tree/main/registerMatrixBatch.py) script. Running the script without parameters provide some help. By default the XML file name is ``registerMatrixBatch.xml``. If the XML file exists, the script does not proceed to avoid overwriting existing XML files.

There are three use cases.

1. **The operator is going to register a single matrix.**
   In this case the operator must provide the matrix barcode, the batch to which it belongs, its type (as a number between 1 and 3) and the producer (currently a number between 1 and 12). For example 
```
python3 registerMatrixBatch.py --barcode 23 --batch TestBatch --producer 2 --type 3
Registering matrix PRE0000000023 of type 3 made by producer 2
```

2. **The operator registers several matrices belonging to the same batch.**
   In this case the operator must provide the matrix barcode, the batch to which it belongs, its type (as a number between 1 and 3) and the producer (currently a number between 1 and 12). For example 
```
python3 registerMatrixBatch.py --barcode 23 --batch TestBatch --producer 2 --type 3
Registering matrix PRE0000000023 of type 3 made by producer 2
```

3. **The operator wants to register a number of matrices from the same producer and of the same type, with successive barcodes.**
   In this case the operator must provide the matrix barcode, the batch to which it belongs, its type (as a number between 1 and 3) and the producer (currently a number between 1 and 12). For example 
```
python3 registerMatrixBatch.py --barcode 23 --batch TestBatch --producer 2 --type 3
Registering matrix PRE0000000023 of type 3 made by producer 2
```