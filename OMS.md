# OMS development

OMS is the tool chosen to monitor the construction.
A virtual machine `oms-mtd.cern.ch` has been setup as the source of information for the OMS. The data provided by the latter can be visualised pointing a browser to https://vocms0184.cern.ch/mtd/test/no_controller (need a tunnel).

### How to create data for the OMS web interface

1. log into `oms-mtd` as root
2. cd to `/home/dev/oms-mtd`
3. create an *endpoint* editing a file like `db2json`
4. run `createEndpoint.py --subsystem mtd --attributes [db2json] --paths [path] --identifying [id]` where `[path]` is a string that identify the endpoint (e.g. `parts` in the example) and `[id]` is the primary key of the corresponding table (e.g. `[barcode]` in the example). `[db2json]` is the endpoint description file.
5. run `mvn package`
6. stop and restart the server using `stop.pl` and `start.sh`

The above procedure generates and compiles the java code needed for creating the pages displayed by OMS. All the information needed is in `db2json` which describes the content of the data.

The example `db2json` is as follows
```
{
  "db" : {
      "table" : "CMS_MTD_CORE_CONSTRUCT.PARTSVIEW"
  },
  "attributes" : [ {
    "api" : {
      "attribute" : "barcode",
      "units" : "",
      "description" : "barcode uniquely identifying the part",
      "type" : "String",
      "searchable" : true,
      "sortable" : true,
      "identifying" : false
    },
    "db" : {
      "column" : "BARCODE",
      "type" : "VARCHAR2"
    }
  }, {
    "api" : {
      "attribute" : "batch",
      "units" : "",
      "description" : "batch number",
      "type" : "String",
      "searchable" : true,
      "sortable" : true,
      "identifying" : false
    },
    "db" : {
      "column" : "BATCH_NUMBER",
      "type" : "VARCHAR2"
    }  
  }, {
    "api" : {
      "attribute" : "type",
      "units" : "",
      "description" : "kind of part",
      "type" : "String",
      "searchable" : true,
      "sortable" : true,
      "identifying" : false
    },
    "db" : {
      "column" : "DISPLAY_NAME",
      "type" : "VARCHAR2"
    }
  }, {
    "api" : {
      "attribute" : "location",
      "units" : "",
      "description" : "current location of a part",
      "type" : "String",
      "searchable" : true,
      "sortable" : true,
      "identifying" : false
    },
    "db" : {
      "column" : "LOCATION_NAME",
      "type" : "VARCHAR2"
    }
  }, {
    "api" : {
      "attribute" : "producer",
      "units" : "",
      "description" : "part producer",
      "type" : "String",
      "searchable" : true,
      "sortable" : true,
      "identifying" : false
    },
    "db" : {
      "column" : "MANUFACTURER_NAME",
      "type" : "VARCHAR2"
    }
  }, {
    "api" : {
      "attribute" : "pdata",
      "units" : "",
      "description" : "data associated to the part by the produced",
      "type" : "String",
      "searchable" : true,
      "sortable" : true,
      "identifying" : false
    },
    "db" : {
      "column" : "BATCH_INGOT_DATA",
      "type" : "VARCHAR2"
    }
  }, {
    "api" : {
      "attribute" : "operator_comment",
      "units" : "",
      "description" : "Comments collected during visual inspection",
      "type" : "String",
      "searchable" : true,
      "sortable" : true,
      "identifying" : false
    },
    "db" : {
      "column" : "OPERATORCOMMENT",
      "type" : "VARCHAR2"
    }      
  } ] 
}
```

In this file, `PARTSVIEW` is an Oracle view defined by the owner `CMS_MTD_CORE_CONSTRUCT`. The structure of the view is the same as for the table shown in OMS.

### Editing the look of the page
To edit the OMS page you have to authenticate, then you can use the three dots menu to access `Edit page`. Then you can edit the individual *portlets* (panels) clicking on the pencil.