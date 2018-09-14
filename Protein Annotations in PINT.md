# Annotations
The annotations that are automatically imported are UniProtKB and OMIM

* UniProtKB
The [pint annotations](https://github.com/proteomicsyates/PINT/tree/master/pint.annotations) module takes care of retrieving and storing at the server the protein annotations of all the proteins stored in the server.  
These annotations will be stored at the server folder at: *PINT_HOME_PATH/uniprot*
It will create a subfolder for each new release that is found, and it will do it automatically.  
  
 * OMIM
The import of OMIM annotations is made using the API provided at (https://omim.org/api). But in order to use it, you have to register in OMIM to get an API key that you should include in the [configuration](How-to-install-PINT#configuration).


Other external resources that are linked:

* [PRIDE Cluster](https://www.ebi.ac.uk/pride/cluster/)
* [IntAct](https://www.ebi.ac.uk/intact/) database
* [ComplexPortal](https://www.ebi.ac.uk/complexportal/)