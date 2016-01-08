**1. Download the samples fastq files from GEO database using their accession numbers using fastq-dump tool.**

     Step 1: Put the PBS.converttofastq_auto and fastqdump.sh scripts under the same directory.
     Step 2: Prepare the list of the sample accessions numbers that you need to download from the GEP database.
     Step 3: Update the paths of the folders and tools in both the scripts example accession file path, Output path, etc.

**Note:** Fastq-dump will download the raw .sra files in your home directory before converting them into fastq format. If      there is some space constraint on your home directory, you can change the default download path by using vdb-config tool in sratoolkit.

**2. Check the quality of the fastq files. (Optional)**

   Step 1: Put the 

**3. Trim the low-quality reads and adapters from the end of the reads. (Optional)**

**4. Sequence alignment to the reference genome using tophat.**

     Step 1: Put the PBS.tophat_auto and tophat.sh scripts under the same directory.
     Step 2: Update the paths of the folders and tools in both the scripts example fastq files path, Output path, PBS header etc.

**5. Assemble the transcripts using cufflinks.**

     Step 1: Put the PBS.cufflinks and cufflinks.sh scripts under the same directory.
     Step 2: Update the paths of the folders and tools in both the scripts example Tophat Output path, Cufflinks Output path, PBS header etc.

**6. Merge the output from cufflinks using cuffmerge.**

**7. Differential expression analysis using cuffdiff.**


