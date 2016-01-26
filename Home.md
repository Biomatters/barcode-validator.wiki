# Welcome
The barcode validator is currently in development.

# Release Notes
## v1.0.1 (18 December 2014)
* Exposed options for the MUSCLE alignment that occurs during PCI calculation.
* Made the report more compatible between versions of Geneious.

## v1.0 (16 December 2014)
* The research tool is now feature complete.  Here is the list of changes for this version:
* Added the ability to calculate PCI scores for sequences.
* Added the ability to map traces to barcode sequences using mapping XML file from GenBank.
* Added the ability to re-order columns within groups.
* Added a label in the options dialog that shows the count of the parameter sets that will be generated.
* Added sequence length and barcode length columns.
* Some improvements to the report document.

## v0.5 (27 November 2014)
### Major Changes ####
* Added the ability to trim by primers.
* The pipeline now saves copies of trimmed sequences with trim regions annotated before applying trims.
* All validation tasks are now run on each of the trimmed traces in addition to generated the consensus sequence.
* Converted the basic report table to a sortable table that includes more statistics from the validations.
* Added the ability to export tables into CSV format.
* Reduced memory usage when processing inputs.

**Note**: Any reports generated in previous versions are incompatible with this version and should be deleted.

### v0.5.1 (3 December 2014)
* Added the ability for the user to specify which columns are the process ID and the trace name in the BOLD trace list file.

## v0.2 (4 November 2014)
* Added the ability to specify multiple values for pipeline options and run all possible permutations of options in a batch operation.
* Added the ability to select multiple reports for a summary view.
* Supports using input from BOLD with TRACE_FILE_INFO.txt file.
* We now produce our own consensus sequences that uses quality to call bases rather than use the one created by CAP3.
* Assemblies now link back to trace documents and preserve chromatogram and quality information for assembled traces.
* Trace quality validation now annotates bad quality region of a trace.
* Various improvements to the basic validation report.

## v0.1 (6 October 2014)
First alpha release.

This version will take traces and barcodes linked by their names and run each set through the following:

1. Trim the traces using the modified Mott algorithm.  (Same trimming as PHRED). 
1. Trace validation: Check the traces have sufficient quality.
1. Assemble the trimmed traces using CAP3.
1. Extract the consensus from the assembly
1. Barcode validation: Check that the consensus sequence matches the provided FASTA file.
1. Produce a static report with links back to input and generated documents.

### v0.1.1 (7 October 2014)
Bundle a Cygwin runtime library so that CAP3 can be run on Windows with minimal effort.