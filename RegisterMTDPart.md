**If you receive a new package from a manufacturer, you must record in the DB the parts inside the package.**

In the following, `[this]` represents some text that you should know how to identify. See the corresponding links to get further help. If `[this]` contains blanks, it must be written in single quotes: e.g., `'Test Batch'`.

1. Preliminary operations<br>
   * Know your location ([`[location]`](IdentifyTheLocation))
   * Identify the producer ([`[producer]`](IdentifyTheProducer))
   * Identify the batch number ([`[batch]`](IdentifyTheBatch))
   * Get the part type ([`[type]`](IdentifyTheType))

1. The parcel contains one part<br>
   * Attach the barcode on the part (`[barcode]`)
   * `python3 registerMTDPart.py -b [batch] -x [barcode] -p [producer] -t '[type]' -l [location]`
   * __EXAMPLE__ `python3 registerMTDPart.py -b TestBatch -x 1024 -p 3 -t 'LYSOMatrix #2' -l Roma`

1. The parcel contains more than one parts from the same producer, from the same batch, and of the same type. We assume that they will get consecutive barcode numbers.<br>
   * Count the parts (`[nparts]`)
   * Attach the barcodes to all the parts (`[first barcode]`)
   * `python3 registerMTDPart.py -b [batch] -x [barcode] -p [producer] -t '[type]' -l [location] -n [nparts]`
   * __EXAMPLE__ `python3 registerMTDPart.py -b TestBatch -x 1024 -p 3 -t 'LYSOMatrix #2' -l Roma -n 10`

1. The parcel contains more than one parts, from possibly different producers, and/or types, from the same batch. 
   * [Prepare](PrepareCSVFile) a CSV file containing the data of the parts to be registered (`[csv filename]`)
   * `python3 registerMTDPart.py -b [batch] -f [csv filename] -l [location]`
   * __EXAMPLE__ `python3 registerMTDPart.py -b TestBatch -f myLastCSVFile.csv -l Roma`

1. The parcel contains parts from different batches.
   * Sort the parts per batch
   * For each batch apply one of the above recipes
  