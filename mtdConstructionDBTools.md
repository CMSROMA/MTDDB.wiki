## **mtdcdb**

`from mtdConstructionDBTools import mtdcdb`

`mtdcdb` is intended to help in building the XML structures needed to upload data to the MTD construction database

### *general services*

* [`initiateSession(user = None, port = 50022)`]()<br>
Initiate a multiplexed ssh session, such that the password is requested only once for the user, when a transfer to `dbloader-mtd` is requested. Need to configure ssh adding a line `ControlPath ~/.ssh/control-%h-%p-%r` to `.ssh/config`.

* [`terminateSession(user = None, port = 50022)`]()<br>
Terminate the session started with `initiateSession()`. 

* [`mtdhelp(shrtOpts = '', longOpts = '', helpOpts = '', err = 0, hlp = '')`](mtdhelpExample)<br>
Used in scripts to provide help about their usage. It assumes that you use `getopt` to define short and long options to the script. It prints a generic help message passed as `hlp`. Passing short and long options, together with a list of strings, each of which contains a short help message for the corresponding option, prints a well formatted help message. It returns `err`.

* [`writeToDB(port = 50022, filename = 'registerMatrixBatch.xml', dryrun = False, user = None)`](writeToDBexample)<br>
Actually upload file `filename` to `dbloader-mtd.cern.ch` using `ssh` on port `port`, unless `dryrun` is `True`. The user is set to the username of the person running it, unless provided vis `user`.

* [`transfer(xml, filename = None, dryrun = False, user = None)`]()<br>
Transfer the XML structure to the `dblaoder`. A session must be previously initiated with `initiateSession()`. Internally calls `writeToDB()`.

* [`root()`](rootExample)<br>
Creates the root element in the XML structure.

* [`mtdxml(root)`](mtdxmlExample)<br>
Returns `root` (an XML structure) as a string.

### *xml elements management*
* [`attribute(parent, name, value)`]()<br>
Append an attribute with name `name` and value `value` to the `parent` XML.

* [`addDataSet(parent, dataset)`](exampleNewCondition)<br>
Add a dataset to the `parent` XML. A dataset is a dictionary with barcodes as keys and a list of dictionaries as value. The dictionaries in the list contains two elements each: `name` and `value`. `name` should correspond to the column name in the corresponding table in the DB, while `value` is its content. The example shows how to build the `dataset`. This function is used internally in `newCondition()` to attach the dataset to each part. 

### *creating objects in DB*

* [`newrun(condition, run = {}, begin = None, end = None)`](exampleNewCondition)<br>
Used internally to create a run when creating conditions obtained during that run. `run` is a dictionary with the following keys: `type`, `name`, `number`, `comment`, `location`, `user`. If the latter is empty, it is automatically set to the current user. 

* [`part(barcode, kind_of_part, batch = None, attributes = None, manufacturer = None, user = None, location = 'testLab', serial = None)`](partExample)<br>
Returns the XML to define a part whose barcode is `barcode` of type `kind_of_part`. When registering a part one can specify its `batch`,
`manufacturer` name, `serial` number, and `attributes`, if any. The part is assumed to be in `location`. The person who registered the part is assumed to be who ran the code, unless `user` is provided. All parameters are in the form of a string, but `attributes` that must be passed as a list of dictionaries. Each dictionary in the list must have two keys: `NAME` and `VALUE`.

* [`mtdcreateMatrix(parts, barcode, Xtaltype, manufacturer, batchIngot, laboratory, serial = 'None', user = None, multiplicity = 16)`](mtdCreateMatrixExample)<br>
Returns the XML structure for a LYSO array (aka a matrix). Its children are automatically created whose barcode is `barcode-XX` where `XX` is a number between 0 and 15. To create the corresponding XML structure for a single crystal use `multiplicity = 1`.

* [`newCondition(cmntroot, condition_name, condition_dataset, run, runBegin = None, runEnd = None)`](exampleNewCondition)<br>
Returns the XML structure for conditions. Conditions are the results of a measurement. A condition, which may be composed of many fields, is associated to a run. `cmntroot` can be `None` or any other XML structure: the resulting condition will be a child of it. You must provide a condition dataset in the form of a dictionary whose keys are the barcodes of the measured parts, and whose values are lists of dictionaries. The latter have two entries each: a NAME and a VALUE. NAME is associated to the corresponding column name in the db table, while VALUE will be used to insert a row in this table. `run` details must be provided in the form of a run dictionary (see [`newrun`]() above. 

***

Software created by Giovanni Organtini<br>
INFN-Sez. di Roma (giovanni.organtini@roma1.infn.it)