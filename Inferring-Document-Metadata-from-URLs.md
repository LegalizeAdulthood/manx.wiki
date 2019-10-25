When adding new documents, manx will infer metadata from the document's URL, based on the pattern used at the bitsavers archive.  When adding a document URL manually, manx does the following:
* The filename portion of the URL is checked for the form _part_`_`_title_`_`_date_
  * _part_ is examined to see if it is a likely part number.  Manx will assume it's a part number if it contains numbers.
  * _date_ is examined to see if it is a publication date.  Manx recognizes 4-digit years and 3-letter month combinations, e.g. `Jan1978`
  * If manx recognizes _part_ or _date_ portions of the filename, then whatever remains is assumed to be the title of the document.
* Underscores (`_`) are replaced with spaces in the title

For example, in the URL [http://bitsavers.org/pdf/ibm/370/CICS/SC33-0096-2_IBM_3270_Data_Stream_Device_Guide_Jul1987.pdf](http://bitsavers.org/pdf/ibm/370/CICS/SC33-0096-2_IBM_3270_Data_Stream_Device_Guide_Jul1987.pdf), manx would extract the part number as `SC33-0096-2`, the date as `Jul1987` and the title as `IBM 3270 Data Stream Device Guide`.