**1. Download the samples fastq files from GEO database using their accession numbers using fastq-dump tool.**

     Step 1: Put the PBS.converttofastq_auto and fastqdump.sh scripts under the same directory.
     Step 2: Prepare the list of the sample accessions numbers that you need to download from the GEP database.
     Step 3: Update the paths of the folders and tools in both the scripts example accession file path, Output path, etc.
     Step 4: Run the script on the PBS Cluster. (qsub PBS.converttofastq_auto)

**Note:** Fastq-dump will download the raw .sra files in your home directory before converting them into fastq format. If      there is some space constraint on your home directory, you can change the default download path by using vdb-config tool in sratoolkit.

**2. Check the quality of the fastq files. (Optional)**

     Step 1: Put the fastqc.pbs and fastqc.sh scripts under the same directory.
     Step 2: Update the paths of the folders and tools in both the scripts example fastq files path, PBS header, etc.
     Step 3: Run the script on the PBS Cluster. (qsub fastqc.pbs)
**Note:** The fastqc output will be stored in the same folder as the fastq files.

**3. Trim the low-quality reads and adapters from the end of the reads. (Optional)**

     Step 1: Put the PBS.trimmometric and trimmometric.sh scripts under the same directory.
     Step 2: Update the paths of the folders and tools in both the scripts example fastq files path, Trimmometric Jar Path, PBS header, etc.
     Step 3: Run the script on the PBS Cluster. (qsub PBS.trimmometric) 

**Note:** Only use this tool if there are low-quality reads or adapter content at the end of the reads.

**4. Sequence alignment to the reference genome using tophat.**

     Step 1: Put the PBS.tophat_auto and tophat.sh scripts under the same directory.
     Step 2: Update the paths of the folders and tools in both the scripts example fastq files path, Output path, PBS header, etc.
     Step 3: Run the script on the PBS Cluster. (qsub PBS.tophat_auto)

**5. Assemble the transcripts using cufflinks.**

     Step 1: Put the PBS.cufflinks and cufflinks.sh scripts under the same directory.
     Step 2: Update the paths of the folders and tools in both the scripts example Tophat Output path, Cufflinks Output path, PBS header, etc.
     Step 3: Run the script on the PBS Cluster. (qsub PBS.cufflinks)

**6. Merge all of your assemblies from cufflinks to create a single merged transcriptome file using cuffmerge.**

     Step 1: Copy the PBS.cuffmerge script to your current folder.
     Step 2: Update the paths of the files, folders and tools in both the scripts example Tophat Output path, Cufflinks Output path, PBS header, etc.
     Step 3: Run the script on the PBS Cluster. (qsub PBS.cuffmerge)

**7. Differential expression analysis using cuffdiff.**

     Step 1: Copy the PBS.cuffdiff script to your current folder.     
     Step 2: Change the labels and the paths of the different bam files which are used for differential expression analysis.
     Step 3: Update the paths of the folders and tools in both the scripts example Cuffdiff Output path, Bam files path, PBS header, etc.
     Step 4: Run the script on the PBS Cluster. (qsub PBS.cuffdiff)
