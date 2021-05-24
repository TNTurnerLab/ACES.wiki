### Snakefile Details
The snakefile consists of a few rules:
*   <a name= "RB"><h5>Rule BLAST:</h5></a>
    *   Takes a text input from the folder genomes input document as the subject and the given FASTA file as query and BLASTn the files to create a BLAST output file
*   <a name= "RP"><h5>Rule parse:</h5></a>
    *   Each BLASTn output file will undergo a tagging system which will help identify weather the sequence has met the e-value threshold requirement and query length minimum or not. This starts by sorting through each sequence and finding its sequence length. Then from the query sequence percent set by the user, the program with either tag the sequence 'Y' for yes, or 'N' for no. Those tagged 'N' will automatically be excluded from the final file containing every accepted sequence. At this point, the sequences will also be tagged with their respective e-values. Once completed, the file will be created and moved to final stage of filtering in the rule findThresh.
*   <a name= "RFT"><h5>Rule findThresh:</h5></a>
    *   Using the users applied threshold for the maximum e-value allowed, each sequence will be filtered according to their 'Y'/'N' tag and e-value. The rule looks for sequences tagged 'Y' and checks their e-value score against the users threshold value. If both requirements are met, the sequence is written to the ' *_ Parsed_Final.fa' file. Those sequences with a 'N' tag are automatically excluded out of the final parsed file.   
*   <a name= "RGR"><h5>Rule generateReport:</h5></a>
    *   The rule generates a report for the user to allow a visual of what sequences and files have met the e-value threshold and query length sequence minimum requirement. The file will list all 'Rejected' and 'Accepted' sequences ID's and files, along with a summary of results including Threshold Value Used, Total # of Files, Total # Of Sequences Found, Total # Of Rejected Sequences Found, and Total # Of Accepted Sequences Found. Rejected files will be tagged with any of the three keys: N/L, N/H, N/A. These keys correspond to Sequence Length Did Not Meet % Of Query Length Requirement, E-Value Did Not Meet Threshold Requirements, and No Hits Were Found In This Genome respectively. All genomes from the Ensembl database will also be tagged with the key '@-'.
*   <a name= "RKD"><h5>Rule KeyDoc:</h5></a>  
    *   KeyDoc will generate a file that holds the unique filenames used throughout the pipeline. The RAXML function requires a unique naming schema with no more than ten characters being used. The logic of the naming patterns follows one of two naming techniques. Those files produced by the VGP will have the first letter of the species, followed by the last five values of their id number, file number, and sequence place within the file. File who has been pulled from the Ensembl database will appear to have a '@-' inside the produced document. These files have a naming pattern like those of the VGP files. The first letter indicates the letter the species name starts with. After the first letter, the last 7 unique consecutive characters of the species name, followed by the sequence place within the file. If files have more than 9 sequences as hits, then end value will be noted by a letter of the alphabet starting with 'a' = 10. The file generated is "* NameKey.txt".		 
*   <a name= "RM"><h5> Rule muscle:</h5></a>
    *   MUSCLE is a multiple sequence alignment tool that takes in the user generated parsed file and runs this command.
*  <a name= "RM2"><h5> Rule muscle2:</h5></a>
    * MUSCLE will take the multi sequence alignment file generated from rule muscle and convert the file into a PHYLIP file format. PHYLIP files are plain text files consisting of 10-character header of the sequence name and the sequence alignment.
*   <a name= "RR"><h5> Rule RAXML:</h5></a>
	  * Randomized Accelerated Maximum Likelihood, or RAXML, is a program for creating a phylogenetic analysis of large datasets restricted by maximum likelihood. This specific program will generate tress of best fit which may be used in an external phylogenic tree viewer. The pipeline should export the file '*_RAxML_Output_Phylogenetic_Tree.phy'. RAXML requires many sequences in order to run. If rule does not execute, it may be caused by a small number of sequences in its input file. Try rerunning at lower threshold value or use an external phylogenic tree builder.
*   <a name= "RMG"><h5> Rule MSA2GFA:</h5></a>
    * This rule contains code that is not original to the current maintainer but has been slightly modified for use in the pipeline. Please see Citation for credit, and link to creators GitHub repository. This rule will take the generated multi sequence alignment file and convert it to a Graphical Fragment Assembly file. To view the file, the user must use an external GFA viewer for further analysis.

-------------------------------------------------------------------------------------------------------------------------------
Cleaning Working Directory Rules:

*   <a name= "RC"><h5> Rule Move:</h5></a>
    * Moves BLASTn outputs to generated file in BLAST_Outputfiles_ARCHIVE_For_Genomes_* and will tag BLASTn files with users query file name, threshold value used, and query length value inputted.
*   <a name= "RC"><h5> Rule cleanRAxML:</h5></a>
    * Tags and moves RAxML output to output folder
*   <a name= "RC"><h5> Rule Delete:</h5></a>
    * Removes unnecessary files generated by snakemake.
*   <a name= "RC"><h5> Rule Move:</h5></a>
    * Tags and moves all BLASTn outputs into ' * BLAST_Outputfiles_ARCHIVE_For_Genomes_*' folder so that user may view files or delete
