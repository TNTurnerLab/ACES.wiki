### Output Files Description

When ran successfully these output files should be generated with a unique naming scheme related to user inputted files and input threshold. These names will come from the config.json file's information.

There will be two folders created inside VGP_SnakeFile_Pipeline, one with the tag name of Outputfiles_For_Genomes_ * that will hold the output files generated. Another folder named with the tag BLAST_Outputfiles_ARCHIVE_For_Genomes_ * will hold a copy of all BLASTn files generated. User may choose to delete this folder if they would like. Each generated folder full name will contain the name of the genomes input document, the tag, users query name, and threshold value used.

	Example:
	   path:/VGP-Conservation-Analysis/VGP_SnakeFile_Pipeline/*

		Blast folder output:

			BLAST_Outputfiles_ARCHIVE_For_Genomes_[genomedb_File_Used]_and_Query_[Users_QUERY.fa]_TH_[THRESHOLD_VALUE]

		Output files folder:

			Outputfiles_For_Genomes_[genomedb_File_Used]_and_Query_[Users_QUERY.fa]_TH_[threshold]

--------------------------------------------------------------------------------------------------------------------------------

Filenames will vary:

	These filenames will have the name of the users query file name, threshold value, and query length value in the 
	position where the star (*) is denoted.
		Example:
			[Users_QUERY.fa]_TH_[threshold]_And_Length_[queryLengthPer]_*** OUTPUTFILE ***


1. <h4> '*_blast_results.txt' </h4>

	* Should be generated tagged and moved to a pipeline generated directory in the genomes input document folder. Created 
	  in [Rule BLAST](#RB) , and moved by Rule Move.

		* The series of files that will be generated is created by taking the users query sequence and
		  running a Nucleotide BLAST search on all the genome files. BLAST will generate an alignment of
		  the genome that matched closes with the users query file. Each alignment will be given scores,
		  identities, and E-values. Specifically in this pipeline, the E-value provided is used as the
		  restrictive element that tells the pipeline if the BLASTn sequence is significant or not.

2. <h4> '*_Files_Generated_Report.txt' </h4>

	* Report of all files created from rule ‘BLAST’ and if their hits were significant or not. Generated in [Rule generateReport](#RGR).

		* After all the genomes have run through a BLASTn search:

		  	*_Files_Generated_Report.txt will loop through all parsed files and report back sequences that have 
			and have not met the users threshold e-value requirement, and if the sequence has met the query 
			length minimum.
				
			Inside this file will contain a key for symbols used inside document and sequence IDs with which file 
			they were found in.
			
					Key:
						N/L : Sequence Length Did Not Meet % Of Query Length Requirement
						N/H : E-Value Did Not Meet Threshold Requirements
						N/A : No Hits Were Found In This Genome
					@- : Sequence Is From Ensembl Database

			Below the key will be a summary of the results against applied requirements.

					Example:
					['#']: Threshold Value Used
					#: Total # of Files
					#: Total # Of Sequences Found
					#: Total # Of Rejected Sequences Found
					#: Total # Of Accepted Sequences Found


		  	Finally, sequences are organized into 'Rejected' and 'Accepted' categories. User can physically
			see which sequences, from which genomic file, have meet the e-value threshold requirement, as well 
			as the query length minimum requirement. These sequences in the 'Accepted' categories are those 
			used to generate results.

3. <h4> '*_Parsed_Final.fa' </h4>

	* File is created by [Rule parsed](#RP). Should contain all parsed files that have met the requirements set by user in [Rule findThresh](#RFT).

		* This file contains all raw-unaligned sequences that meet the threshold requirement. User can refer to
		  this file if wanted, but file will be used in the creation of '*_Multi_Seq_Align.fa'.              

			1. <h4> '*_Multi_Seq_Align.aln' </h4>

				* Generated results from [Rule muscle](#RM).

				* This file will contain all sequences that have meet the e-value threshold requirement and query length sequence minimum.More importantly, the sequences have been modified to be arranged in a multi sequence alignment format. This format allows multiple biological sequences to be aligned with one another by length. This formatting caused to show the homology of the sequences and infer about their evolutionary relationships.

4. <h4> '*_NameKey.txt' </h4>

	* This file will contain all the name of all genome files and their respective unique names generated from the VGPA pipeline. Generated in [Rule keyDoc](#RKD) .

		* When converting a multi-sequence alignment to a PHYLIP file format, the formatting only allows for 10
		  characters to be used. This PHYLIP file is necessary for the RAxML execution, however RAxML requires
		  all sequences to be named in a unique manner. To meet this requirement the pipeline generates a unique
		  naming schema for all the genomes files. When looking at the RAxML best tree in a viewer, the unique
		  names will be present. '*_NameKey.txt' will provide user with a document containing all unique names
		  and their corresponding genome file. for a quick visual, filenames that came from the Ensembl genome
		  will have a '#' before its name. The naming scheme for how the ID's were generated follows these patterns.

		1: VGP Genomes:

		    Example: A87025.1.2

				1. A: First letter of the species name: Accipiter_gentilis

				2. 87025: Last five numbers of its unique Genome Collections Accession: GCA_012487025

				3. .1: Version of file number: .1

				4. .2: Sequence order number: Second sequence in species parsed out file.
				       * If there is a letter in place of a value in this position, then starting
				         with sequence number 10, 'a' will denote that sequence. 'b' will denote the 11th sequence and so on.

		2: Ensembl Genomes:

		    Example: AAver1.0.1

				1. A: First letter of the species name: Accipiter nisus

				2. A: First letter of the Genome Assembly

				3. ver1.0: Last six letters of Genome Assembly not including endings:
					- '_v1'
					- 'na-1'
					- '_pig'

				4. .1: Sequence order number: First sequence in species parsed out file.
				       * If there is a letter in place of a value in this position, then starting
				         with sequence number 10, 'a' will denote that sequence. 'b' will denote the
								 11th sequence and so on.

5. <h4>'*_Phy_Align.phy' </h4>

	* Multi sequence file given from rule muscle and converted into a PHYLIP file format. Generated by [Rule muscle2](#RM2).

		* *_Phy_Align.phy is a multisequence alignment file that follows the formatting of PHYLIP files.
		  The file contains a unique id for all the sequences that are hits and found in the file
		  *_Multi_Seq_Align.fa . This file is used as the input to rule [Rule RAXML](#RR), and can be
		  referenced by user at any time. PHYLIPS formatting consist of two main parts a header that
		  describes the dimensions of the alignment, and the sequences itself. To understand ID name,
		  reference *_NameKey.txt. 
		  
	* '* _ Phy_Align.phy.reduced' may also be created, but is not needed for pipeline execution. This file is a compressed form of the PHYLIPS file created.

6. <h4> '*_MSA2GFA.gfa' </h4>  

	* This file will be used in addition to an external GFA viewer and will be generated by [Rule MSA2GFA](#RMG).

		* *_MSA2GFA.gfa is a file originally converted from a multi sequence alignment format to a
		   Graphical Fragment Assembly format. The purpose of a GFA format is to take sequence the
		   sequence graphs made from the assembly, splice the genes in the graph, show overlap in reads,
		   or replicants a variation in a genome. This file needs to export out into an GFA viewer, such
		   as Bandage, in order to view a graph.  

7. <h4> '*_RAxML_bestTree.phy' </h4>

      * The [Rule RAXML](#RR) will generate 4 files total:
          *_RAxML_bootstrap.phy , *_RAxML_bestTree.phy, *_RAxML_bipartitionsBranchLabels.phy, *_RAxML_bipartition.phy, *_RAxML_info.log 

			REFER TO DOC '*_NameKey.txt' FOR NAMING OF SPECIES IN FILES
			* '*_RAxML_bestTree.phy' will need to be viewed in an external phylogenetic viewer. It contains the best
			  scoring maximum likely hood from 100 trees, for a DNA alignment, based on an RAxMLHPC 
			  computing.


    * These files are produced by inputting the '*_Phy_Align.py' into the RAxML program. The program is used for creating a sequential and parallel Maximum Likelihood [1] based deduction of large phylogenetic trees.

8. <h4> Done.log.out and #.log.out </h4>

	* Flags used to indicate job progress, can be kept or erased after use.

*** Files 3, 5, 6, 7 listed above will not generate if there are no file hits ***
