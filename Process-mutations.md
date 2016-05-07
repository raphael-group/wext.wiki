We use the `process_mutations.py` script to convert and filter the SNVs in a MAF file into JSON format. We detail the arguments and file formats below.

### Arguments ###

| **Argument**                       | **Required (Default)**                             | **Description**                                   | 
| ---------------------------------- | -------------------------------------------------- | ------------------------------------------------- |
| -mf/--maf_file                     | True                                               | Path to MAF file. See formatting below.           |
| -o/--output_file                   | True                                               | Path to output file. Output is in JSON format.    |
| -hf/--hypermutator_file            | False (None)                                       | Path to hypermutators file. See formatting below. |
| -ivc/--ignored_variant_classes     | False (Silent, Intron, 3'UTR, 5'UTR, IGR, lincRNA) | Exclude mutations of this variant class. |
| -ivt/--ignored_variant_types       | False (Germline)                                   | Exclude mutations of this variant type. |
| -ivs/--ignored_validation_statuses | False (Wildtype, Invalid)                          | Exclude mutations of this validation status. |
| -h/--help                | False                  | Display usage instructions.                       |
| -v/--verbose             | False (0)              | Choices: 0, 1, 2, 3, 4, 5. Higher values correspond to more verbose output. |


### File formats ###

* **MAF file**. File in mutation annotation format. See the [Mutation Annotation Format Specification](https://wiki.nci.nih.gov/display/TCGA/Mutation+Annotation+Format+(MAF)+Specification) for details, including the sets of allowed variant classes, variant types, and validation statuses.
* **Hypermutators file**. Text file listing of samples/patients classified as hypermutators. One patient/sample per line.


***
_Last modified: 12:40 PM Saturday, May 7, 2016 (EDT)_
