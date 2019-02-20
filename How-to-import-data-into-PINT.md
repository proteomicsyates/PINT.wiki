* [Import data into PINT](How-to-import-data-into-PINT#import-data-into--pint)
* [Example of creation of a simple dataset](How-to-import-data-into-PINT#example-of-creation-of-a-simple-dataset)
* [Templates for importing data](How-to-import-data-into-PINT#templates-for-importing-data)

## Import data into  PINT

### This webpage is being updated right now (from Feb-12 to Feb-22). We apologize if some information is not updated yet, but we are wodking on it.

To import datasets into PINT, click on *Submit* button from the PINT home page.
That will open the new re-designed import datset wizard

![Import dialog question](images/Picture6.png)

To start there is 2 options:
 * you can just click on **Next>>** button on the bottom-right to start a new import dataset process from scratch, or 
 * you can upload a previously saved import dataset progress file and continue a previous submission.
 
After you enter the dataset name and description, you can download the progress of the import process by clicking on the button *save progress* on the top-right and download a file which you can use to continue the process later.  
You can also use it as a template for next datasets you want to import in PINT.   
Go to the [next section](How-to-import-data-into-PINT#templates-for-importing-data) to learn more about using these XML files.  

Then, in the left panel of the wizard you will see the steps that you will need to follow in order to import the dataset. The green arrow highlights the current wizard step. You can go forwards and backwards in any moment to modify each step in any time, unless an action is required by the wizard before you leave the current wizard step.

![Edit experimental design](images/Picture7.png)  

Here we are going to try to explain each of the steps that you have to follow. However, we have tried to include the necessary explanations in the web interfaze. Anyway, we are here to help you on this, and if you have any other suggestion, please let me know.
* **How do you want to call this dataset?**
In this first step you will need to enter a short name, a name and a description for the dataset. The short name will be the one that will appear in the list of datasets on the Browse page and it cannot be changed later since it will determine the direct link to the dataset.
  
 * **Experimental condition(s)**: An experimental condition associated to a sample. 
 This element will create a new tab in which you will have to specify either identification sets or quantification sets (or both).  
 An identification set will be a set of proteins, peptides and/or PSMs defined inside an experimental condition tab, read from a single input file and associated to a single MS run.
 A quantification set will be created if you want to extract quantification measurements (not ratios) associated to proteins, peptides and/or PSMs. It is defined inside an experimental condition tab,  and read from a single input file and associated to a single MS run.
 An experimental condition must have at least one identification set and may have multiple identification sets and quantification sets.  
 * **Sample(s)**: A sample that is associated to an experimental condition and that have some sample characteristics associated to it such as *sample origin*, *organism* or *label*.  
 So, for example, if you have a pooled sample, containing samples from different conditions labelled differently, so will have to create 2 sample items and 2 experimental condition items.
 * **Ratio(s) between conditions**: Quantitative ratio associated to either proteins, peptides or PSMs, between two experimental conditions.
 This element will create a new tab in which you will have to specify which input files contain the ratio values, which MS runs are associated to it and any score or statistical value that may be associated to the ratio values.  
 * **MS run(s)**: an MS run in which proteins, peptides and PSMs where detected.  
 This serves to avoid duplications of proteins, peptides and PSMs in certain cases. For example, if a pooled sample (2 PINT samples from 2 experimental conditions) was analyzed in a single MS run, the user will have to associate the input file containing the identified proteins and peptides with the same MS run in both experimental conditions.  
 * **Input file(s)**: set of input files containing the proteins, peptides and/or PSMs as well as scores or other properties associated to them.  
 You  could select the input files from your computer and upload them, or specify a secure remote server connection (SSH) and a path.
 * **Server connection(s)**: a secure remote server connection (SSH) where input files may be located.
 * **Sample origin(s)**: Tissue or cell line from which the sample was extracted from.  
 * **Organism(s)**: Organism or taxonomy from which the sample was extracted from. 
  Note that if the list of proteins of the dataset contains UniprotKB identifiers or identifiers that can be mapped to Uniprot, the Organism of the proteins will be automatically assigned from the information annotated in UniprotKB.  
 * **Label(s)**: Label associated to a sample.
 
 
 
 
 --- 
 # The information below this line is not updated 
 
## Example of creation of a simple dataset

As an example, we are going to show the different steps you have to make in order to create a simple dataset. For this example, we are going to use a toy dataset contained in this **_[example Excel input file](PME6_Prot1FDR.xlsx)_**. This file contains two tables, one with information about 200 PSMs identified with MASCOT search engine and then other one with the peptide-level quantification.  
  
So, we are going to create a dataset with this file.  
  
First thing to do is to create the experimental design items as:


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
 
