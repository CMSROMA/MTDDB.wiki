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
Upon arrival, operators open the box and attach a barcode to each matrix. The barcode position defines the orientation of the matrix. Part registration consists in generating an XML file and copying it to the ``db-loader`` machine at CERN. The generation of the XML file is done via the [registerMatrixBatch.py](../tree/main/registerMatrixBatch.py) script. Running the script without parameters provide some help. By default the XML file name is ``registerMatrixBatch.xml``. If the XML file exists, the script does not proceed to avoid overwriting existing XML files.

There are three use cases.

1. **The operator is going to register a single matrix.**
   In this case the operator must provide the matrix barcode, the batch to which it belongs, its type (as a number between 1 and 3) and the producer (currently a number between 1 and 12). For example 
```
python3 registerMatrixBatch.py --barcode 23 --batch TestBatch --producer 2 --type 3
Registering matrix PRE0000000023 of type 3 made by producer 2
```
The result is an XML file with the default name containing the definition of the matrix. Note that the barcode must be an integer that is used to construct the full barcode that, for the time being, is PRE0000000000 with the last characters substituted by the actual barcode given in input.

2. **The operator registers several matrices belonging to the same batch.**
   In this case the operator must provide a CSV file containing the data of the matrices to register. Mandatory fields are "barcode", "producer" and "T (mm)" (the latter representing the nominal thickness in mm: 3.75 for type 1, 3.00 for type 2 and 2.40 for type 3). An optional "serial number" column can be added, as well as a "pdata" column. pdata represent data provided by the producer and are free form. Column names are case insensitive and blanks are ignored, as well as any other field. The separator can either be a comma (,) or a semicolon (;). Correspondingly, the decimal separator can be a point (.) or a comma (,).
```
python3 registerMatrixBatch.py --file test.csv --batch TestBatch --output test.xml
    producer t(mm)  barcode                                        comments            serialnumber   pdata
0          1  3,00      175                                 reference array                     NaN   ingot1 middle
1          1  3,00      176                                             NaN                        
2          1  3,75      332                               Array from Milano                     NaN
3          1  3,75      333                               Array from Milano                     NaN
4          1  2,40      334                               Array from Milano                     NaN
5          1  2,40      335                               Array from Milano                     NaN   SIC2012-3.30-26 bottom
6          1  3,00      353         Array from Milano - S.N. A69A 125 1-004                     NaN
7          1  3,00      354         Array from Milano - S.N. A69A 125 1-003                     NaN
8          1  3,00      355         Array from Milano - S.N. A69A 125 1-009                     NaN
9          7  3,00      181                                             NaN                     NaN
10         7  3,00      188                                             NaN                     NaN
11         8  3,00      183                                             NaN                     NaN
12         8  3,00      192                                             NaN                     NaN
13         9  3,00      184                                             NaN                     NaN
14         9  3,00      191                                             NaN          AAA00-874r3:17
15        10  3,00      328                 MS step2 - july 2020 irradition                     NaN
16        10  3,00      329                                        MS step2                     NaN
17        11  3,00      330                MS step2 - single bars not fixed                     NaN
18        11  3,00      331                MS step2 - single bars not fixed                     NaN
19        11  3,00      384  MS step2 - well after the deadline - Serial: 1                     NaN
20        11  3,00      385  MS step2 - well after the deadline - Serial: 2                     NaN
21        12  3,00      351                                        MS step2                     NaN
22        12  3,00      352                                        MS step2                        
23        12  3,00      376                 MS step2 - september 2020 batch                     NaN
24        12  3,00      377                 MS step2 - september 2020 batch    837465-82764-61538-M
Registering matrix PRE0000000175 of type LYSOMatrix #2 made by producer 1
Registering matrix PRE0000000176 of type LYSOMatrix #2 made by producer 1
Registering matrix PRE0000000332 of type LYSOMatrix #1 made by producer 1
Registering matrix PRE0000000333 of type LYSOMatrix #1 made by producer 1
Registering matrix PRE0000000334 of type LYSOMatrix #3 made by producer 1
Registering matrix PRE0000000335 of type LYSOMatrix #3 made by producer 1
Registering matrix PRE0000000353 of type LYSOMatrix #2 made by producer 1
Registering matrix PRE0000000354 of type LYSOMatrix #2 made by producer 1
Registering matrix PRE0000000355 of type LYSOMatrix #2 made by producer 1
Registering matrix PRE0000000181 of type LYSOMatrix #2 made by producer 7
Registering matrix PRE0000000188 of type LYSOMatrix #2 made by producer 7
Registering matrix PRE0000000183 of type LYSOMatrix #2 made by producer 8
Registering matrix PRE0000000192 of type LYSOMatrix #2 made by producer 8
Registering matrix PRE0000000184 of type LYSOMatrix #2 made by producer 9
Registering matrix PRE0000000191 of type LYSOMatrix #2 made by producer 9 (serial #: AAA00-874r3:17)
Registering matrix PRE0000000328 of type LYSOMatrix #2 made by producer 10
Registering matrix PRE0000000329 of type LYSOMatrix #2 made by producer 10
Registering matrix PRE0000000330 of type LYSOMatrix #2 made by producer 11
Registering matrix PRE0000000331 of type LYSOMatrix #2 made by producer 11
Registering matrix PRE0000000384 of type LYSOMatrix #2 made by producer 11
Registering matrix PRE0000000385 of type LYSOMatrix #2 made by producer 11
Registering matrix PRE0000000351 of type LYSOMatrix #2 made by producer 12
Registering matrix PRE0000000352 of type LYSOMatrix #2 made by producer 12
Registering matrix PRE0000000376 of type LYSOMatrix #2 made by producer 12
Registering matrix PRE0000000377 of type LYSOMatrix #2 made by producer 12 (serial #: 837465-82764-61538-M)
```
In this case the operator will find the test.xml file on the working directory. The script shows the structure of the CSV file before generating the XML file.

3. **The operator wants to register a number of matrices from the same producer and of the same type, with successive barcodes.**
   In this case the operator must provide the first barcode in a sequence, the batch to which the matrices belong, their type (as a number between 1 and 3) and the producer (currently a number between 1 and 12). In this case all the matrices must be of the same type and be produced by the same manufacturer.
```
python3 registerMatrixBatch.py --barcode 6700 --n 10 --batch 'Batch with blanks' --output test-seq.xml --type 1 --producer 11
Registering matrix PRE0000006700 of type 1 made by producer 11
Registering matrix PRE0000006701 of type 1 made by producer 11
Registering matrix PRE0000006702 of type 1 made by producer 11
Registering matrix PRE0000006703 of type 1 made by producer 11
Registering matrix PRE0000006704 of type 1 made by producer 11
Registering matrix PRE0000006705 of type 1 made by producer 11
Registering matrix PRE0000006706 of type 1 made by producer 11
Registering matrix PRE0000006707 of type 1 made by producer 11
Registering matrix PRE0000006708 of type 1 made by producer 11
Registering matrix PRE0000006709 of type 1 made by producer 11
```
Parameter ``n`` tells the system how many matrices to generate. If the batch identifier contains blank, the id must be written in quotes.

The XML file looks like that:
```
<?xml version='1.0' encoding='UTF-8' standalone='yes'?>
<ROOT encoding="xmlns:xsi=http://www.w3.org/2001/XMLSchema-instance">
  <PARTS>
    <PART mode="auto">
      <KIND_OF_PART>Batch/Ingot</KIND_OF_PART>
      <BARCODE>Batch with blanks</BARCODE>
      <RECORD_INSERTION_USER>organtin</RECORD_INSERTION_USER>
      <LOCATION>Roma</LOCATION>
      <PREDEFINED_ATTRIBUTES/>
      <CHILDREN>
        <PART mode="auto">
          <KIND_OF_PART>LYSOMatrix #1</KIND_OF_PART>
          <BARCODE>PRE0000006700</BARCODE>
          <SERIAL_NUMBER>None</SERIAL_NUMBER>
          <RECORD_INSERTION_USER>organtin</RECORD_INSERTION_USER>
          <LOCATION>Roma</LOCATION>
          <BATCH_NUMBER>TestBatch</BATCH_NUMBER>
          <MANUFACTURER>Producer_11</MANUFACTURER>
          <PREDEFINED_ATTRIBUTES/>
          <CHILDREN>
            <PART mode="auto">
              <KIND_OF_PART>singleBarCrystal</KIND_OF_PART>
              <BARCODE>PRE0000006700-0</BARCODE>
              <RECORD_INSERTION_USER>organtin</RECORD_INSERTION_USER>
              <LOCATION>Roma</LOCATION>
              <PREDEFINED_ATTRIBUTES/>
            </PART>
            ...
          </CHILDREN>
        </PART>
      </CHILDREN>
    </PART>
    ...
  </PARTS>
</ROOT>
```
As seen, for each matrix, single crystals are automatically added to the DB, whose identifier is the barcode of the matrix to which they belong, followed by a number from 0 to 15.

The script produces two XML files: `xxx.xml` and `cond-xxx.xml`. The latter contains data collected during registration, such as pdata and/or operator comments.

### Loading data into the DB
Data are automatically uploaded at CERN adding the option `--write` to the command. In order for the option to work, the user must be authorised (please contact giovanni.organtini@roma1.infn.it for that must declare you as belonging to the CERN e-group cms-mtd-db in https://e-groups.cern.ch/e-groups/). By default, we assume that the local username coincides with the username of the user at CERN. If not, you need to add the option `--user` followed by your username at CERN.
 
Before using the `--write` option, the user must open an ssh tunnel:
```
ssh -L 50022:dbloader-mtd.cern.ch:22 <your-cern-username>@lxplus.cern.ch
```
<!-- backup machine
```
ssh -L 50022:oms-mtd.cern.ch:22 <your-cern-username>@lxplus.cern.ch
```
**NB** The `oms-mtd` machine is intended for browsing data in the DB. It is temporarily used as a db-loader as a backup solution.
-->

As an alternative, still using the tunnel, The resulting XML files can be manually copied onto the ``db-loader`` machine, in the right order: 
```
scp -P 50022 -oNoHostAuthenticationForLocalhost=yes registerMatrixBatch.xml <your-cern-username>@localhost:/home/dbspool/spool/mtd/int2r/<new-name>.xml
scp -P 50022 -oNoHostAuthenticationForLocalhost=yes cond-registerMatrixBatch.xml <your-cern-username>@localhost:/home/dbspool/spool/mtd/int2r/<new-name>.xml
```
<!--
```
scp -P 50022 -oNoHostAuthenticationForLocalhost=yes registerMatrixBatch.xml <your-cern-username>@localhost:/home/dev/dbloader/xml/<new-name>.xml
```
-->
The content of the files is then automatically loaded into the DB. Logs of the operations can be found on ``db-loader``:

```
ssh -p 50022 <your-cern-username>@localhost ls /home/dbspool/logs/mtd/int2r
```
<!--
```
ssh -p 50022 <your-cern-username>@localhost ls /home/dev/dbloader/logs
```
-->
You can then retrieve them or just look at their content as
```
ssh -p 50022 <your-cern-username>@localhost cat /home/dbspool/logs/mtd/int2r/<new-name>.xml
```
<!--
```
ssh -p 50022 <your-cern-username>@localhost cat /home/dev/dbloader/logs/mtd/<filename>
```
-->

Before being able to `scp` files to the db-loader, you must be authorised. To this purpose ask the administrators to create a local user with the same credentials of your `lxplus` account at CERN.

### Conventions
Numbering of matrices according to a mail exchanged between R. Paramatti, M. Lucchini and G. Organtini
type #1: 3.75 mm
type #2: 3.00 mm
type #3: 2.40 mm
Consistent with market survey. Type #1 is the innermost type (eta=0).