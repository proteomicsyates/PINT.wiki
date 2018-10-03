* [Import data into PINT](How-to-import-data-into-PINT#import-data-into--pint)
* [Templates for importing data](How-to-import-data-into-PINT#templates-for-importing-data)

## Import data into  PINT

To import datasets into PINT, click on *Submit* button from the PINT home page.
That will open a new dialog asking whether you want to start the import from a previously created import data configuration file or not:

![Import dialog question](images/Picture2.png)

If you click **Yes**, you will be able to use a XML file that was created previously in another dataset import session.  
When you are creating a dataset, all the information that you setup can be stored in a file that then can be used later to continue to add more information to the dataset or to modify it to use it as a template for importing other datasets.   
Go to the [next section](How-to-import-data-into-PINT#templates-for-importing-data) to learn more about using these XML files.  

If you click **No**, you can import a new dataset from scratch.  You will see the following page in which at the left you will have to set the elements of your experimental design and at the right these elements will be editable:  

![Edit experimental design](images/Picture4.png)  

The items that you need to create in order to define a dataset are the ones here (explained below):

![Project items](images/Picture5.png)

 * ***Experimental condition(s)***:
 * ***Ratio(s) between conditions***:
 * ***Sample(s)***:
 * ***MS run(s)***:
 * ***Input file(s)***:
 * ***Server connection(s)***:
 * ***Sample origin(s)***:
 * ***Organism(s)***:
 * ***Label(s)***:
 
## Templates for importing data

By clicking on **Yes** on the dialog described above, you will be able to use a XML file as template for creating a new dataset. The template is simply a XML file in which all the experimental design is linked with the input files. It can be used to add more information to a dataset that wasn't submitted yet, or to create a new dataset by modifying some information (such as the input files) but using all the experimental design structure defined in a previous dataset submission.

In order to use the file, select it and click on **Send** button:

![Upload template XML](images/Picture3.png)

If the file is valid, this will create all the project items representing the experimental design of the dataset.

Here you have some templates you can use:

[**template1.xml**](https://github.com/proteomicsyates/PINT/raw/master/project_cfg_templates/template1.xml)
 This template is the one you should use when you have a single Excel table with peptide level ratios. so that you will need the following columns in your table, in this order:
  * acc (column A - sheet 1)
  * description (column B - sheet 1)
  * sequence (column C - sheet 1)
  * pep score 1 (column D - sheet 1)
  * pep score 2 (column E - sheet 1)
  * ratio (column F - sheet 1)
  * ratio score  (column G - sheet 1)
  
Here you can take a look to it. If you know a little bit about XML, you can notice how elements of the experimental design and columns from the excel file are referenced between them:     
 ```
 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<pint_import_cfg importID="47">
    <fileSet>
        <file id="Excel file with ratios" url="file:/Z:/share/Salva/data/PInt/data/47/Excel%20file%20with%20ratios/EXCEL/PME6_Prot1FDR.tsv" name="PME6_Prot1FDR.tsv">
            <format>excel</format>
            <sheets>
                <sheet id="Excel file with ratios##sheet1">
                    <column id="Excel file with ratios##sheet1##A" header="acc" number="false"/>
                    <column id="Excel file with ratios##sheet1##B" header="description" number="false"/>
                    <column id="Excel file with ratios##sheet1##C" header="sequence" number="false"/>
                    <column id="Excel file with ratios##sheet1##D" header="pep score 1" number="false"/>
                    <column id="Excel file with ratios##sheet1##E" header="pep score 2" number="false"/>
                    <column id="Excel file with ratios##sheet1##F" header="ratio score" number="false"/>
                    <column id="Excel file with ratios##sheet1##G" header="ratio" number="false"/>
                </sheet>
            </sheets>
        </file>
    </fileSet>
    <project name="Excel_2cond_PeptideLvlRatios" release_date="2018-09-12-07:00" tag="template1">
        <description>Project template for a excel file with peptides and peptide level ratios</description>
        <experimental_conditions>
            <experimental_condition id="Condition A" sampleRef="Sample A">
                <description></description>
                <identification_info>
                    <excel_ident_info msRunRef="Run 1">
                        <protein_accession groups="true" group_separator="," columnRef="Excel file with ratios##sheet1##A">
                            <regexp>.*</regexp>
                        </protein_accession>
                        <protein_description groups="true" group_separator="," columnRef="Excel file with ratios##sheet1##B">
                            <regexp>.*</regexp>
                        </protein_description>
                        <sequence columnRef="Excel file with ratios##sheet1##C"/>
                        <psm_score score_name="Mascot:expectation value" score_type="Mascot expect value" columnRef="Excel file with ratios##sheet1##D"/>
                        <psm_score score_name="Mascot:score" score_type="Mascot score" columnRef="Excel file with ratios##sheet1##E"/>
                    </excel_ident_info>
                </identification_info>
            </experimental_condition>
            <experimental_condition id="Condition B" sampleRef="Sample B">
                <description></description>
                <identification_info>
                    <excel_ident_info msRunRef="Run 1">
                        <protein_accession groups="true" group_separator="," columnRef="Excel file with ratios##sheet1##A">
                            <regexp>.*</regexp>
                        </protein_accession>
                        <protein_description groups="true" group_separator="," columnRef="Excel file with ratios##sheet1##B">
                            <regexp>.*</regexp>
                        </protein_description>
                        <sequence columnRef="Excel file with ratios##sheet1##C"/>
                        <psm_score score_name="Mascot:score" score_type="Mascot:score" columnRef="Excel file with ratios##sheet1##E"/>
                        <psm_score score_name="Mascot:expectation value" score_type="Mascot:expectation value" columnRef="Excel file with ratios##sheet1##D"/>
                        <discard_decoys>Reverse</discard_decoys>
                    </excel_ident_info>
                </identification_info>
            </experimental_condition>
        </experimental_conditions>
        <ratios>
            <peptide_amount_ratios>
                <excel_ratio name="Ratio 1" columnRef="Excel file with ratios##sheet1##G" msRunRef="Run 1">
                    <numerator conditionRef="Condition A"/>
                    <denominator conditionRef="Condition B"/>
                    <ratio_score score_name="confidence score" score_type="probability" columnRef="Excel file with ratios##sheet1##F"/>
                </excel_ratio>
            </peptide_amount_ratios>
        </ratios>
        <msRuns>
            <msRun id="Run 1" path="" date="2018-09-12-07:00"/>
        </msRuns>
        <experimental_design>
            <sampleSet>
                <sample id="Sample A" organismRef="Homo sapiens" tissueRef="cerebellar cortex" labelRef="LIGHT">
                    <description></description>
                </sample>
                <sample id="Sample B" organismRef="Homo sapiens" tissueRef="cerebellar cortex" labelRef="HEAVY">
                    <description></description>
                </sample>
            </sampleSet>
            <organismSet>
                <organism id="Homo sapiens">
                    <description>9606</description>
                </organism>
            </organismSet>
            <tissueSet>
                <tissue id="cerebellar cortex">
                    <description></description>
                </tissue>
            </tissueSet>
            <labelSet>
                <label id="LIGHT"/>
                <label id="HEAVY"/>
            </labelSet>
        </experimental_design>
    </project>
</pint_import_cfg>
```  

We will post more examples, with screenshots soon (probably in October).
 
