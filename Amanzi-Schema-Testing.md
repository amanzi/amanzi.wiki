# Amanzi Schema

## Validating Amanzi XML Input Files 

### Background
The Amanzi XML input file specification version 2.1 is written using XML Schema version 1.1. The specification takes advantage of additional features introduced in version 1.1. Akuna utilizes the Xerces package to generate and parse XML. Amanzi also utilizes the Xerces packages to parse the XML input file. However, currently Xerces has only implemented the XML Schema 1.1 in the Java implementation and not the C++ implementation. Therefore Akuna in able to write, read, and validate the 1.1 schema. But Amanzi is able to read but not validate the 1.1 schema features.

### Validator in a Jar

#### Downloading
To aid users in developing their input files outside of Akuna, the validator developed within Akuna has been made into a stand alone Java jar. Download and untar the compressed tar file linked here 
[AmanziReader.tar.gz](files/schema/AmanziReader.tar.gz). 

#### Directory Structure and current schema file (amanzi.xsd)
The directory structure contains the file AmanziReader/resources/amanzi.xsd. This is the Amanzi input file schema that will be used by the validator. To ensure that you are validating against the most recent version of the schema either replace this file with the schema file (or soft link to the schema file) from your installation of Amanzi located in
``` 
    /path/to/install/bin/amanzi.xsd 
```
or repository the corresponding source code
```
   /path/to/amanzi/doc/input_spec/schema/amanzi.xsd
```
Or download from the source on github: amanzi/doc/input_spec/schema/amanzi.xsd​

#### Running the validator
A minimum of Java 1.6, 64-bit installation is required. Note if you run on NERSC, you will likely need to load the default Java module with "module load java".   Run using the command
```
   java -jar path/to/AmanziReader.jar
```
A text editing window will open. Use the File menu in the upper left to select and open your input file. Colored dots in the left column will indicate errors with error messages at the bottom of the window. The file is interactively revalidated as updates are made. When no more colored dots appear the all validation and Akuna checks have been passed.

#### Tips
You can update the input file to conform to the schema, or the schema itself (this is why the soft link is handy, because editing within the repo will help ensure you share your updates).  Simply reload the input file from the menu, it will reload the schema as well (so it gets those updates too).

Note you can edit the input file in the window directly to experiment with corrections.  However, these will not be saved.  You need to make sure you transcribe any updates you like to the original input file and commit/push those there as appropriate.

## Amanzi XML Synchronizing the Schema and Input Specification
The goal of this section is to identify and document inconsistencies and proposed changes to the input specification and corresponding shema.  We have two github issues related to the schema:

 * Verify input files pass the schema check: [#244](https://github.com/amanzi/amanzi/issues/244)
 * Track updates and testing of the schema: [#246](https://github.com/amanzi/amanzi/issues/246)




