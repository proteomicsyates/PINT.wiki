* [Import data into PINT](How-to-import-data-into-PINT#import-data-into--pint)
* [Templates for importing data](How-to-import-data-into-PINT#templates-for-importing-data)

## Import data into  PINT

To import datasets into PINT, click on *Submit* button from the PINT home page.
That will open a new dialog asking whether you want to start the import from a previously created import data configuration file or not:

![Import dialog question](images/Picture2.png)

If you click **Yes**, you will be able to use a XML file that was created previously in another dataset import session.  
When you are creating a dataset, all the information that you setup can be stored in a file that then can be used later to continue to add more information to the dataset or to modify it to use it as a template for importing other datasets.   
Go to the [next section](How-to-import-data-into-PINT#templates-for-importing-data) to learn more about using these XML files.  

If you click **No**, you can import a new dataset from scratch.  


## Templates for importing data

By clicking on **Yes** on the dialog described above, you will be able to use a XML file as template for creating a new dataset. The template is simply a XML file in which all the experimental design is linked with the input files. It can be used to add more information to a dataset that wasn't submitted yet, or to create a new dataset by modifying some information (such as the input files) but using all the experimental design structure defined in a previous dataset submission.

In order to use the file, select it and click on **Send** button:

![Upload template XML](images/Picture3.png)

If the file is valid, this will create all the project items representing the experimental design of the dataset.

Here you have some templates you can use:

[**template1.xml**](https://github.com/proteomicsyates/PINT/raw/master/project_cfg_templates/template1.xml)
 This template is the one you should use when you have a single Excel table with peptide level ratios. so that you will need the following columns in your table, in this order:
  * acc
  * description
  * sequence
  * pep score 1
  * pep score 2
  * ratio
  * ratio score  
You can also open the file and see the references between elements if that helps.  

We will post more examples, with screenshots soon (probably in October).
 
