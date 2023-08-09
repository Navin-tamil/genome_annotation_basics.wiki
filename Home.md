Welcome to the genome_annotation_basics Wiki!

# Genome Annotation
Genome annotation is the process of attaching biological information to sequences. It consists of three main steps:

* identifying portions of the genome that do not code for proteins
* identifying elements on the genome, a process called gene prediction, and
* attaching biological information to these elements.

Genome annotation is the process of deriving the structural and functional information of a protein or gene from a raw data set using different analysis, comparison, estimation, precision, and other mining techniques. Genome annotation is essential because the sequencing of the genome or DNA generates sequence information without its functional role. After the genome is sequenced, it must be annotated to bring more logical information about its structural features and functional roles

## Structural Annotation
ORF, Gene Structure, Motifs, and Coding regions
## Functional Annotation
Biological and Biochemical functions, Gene regulation and gene interaction, Gene expression.


![image](https://github.com/Navin-tamil/genome_annotation_basics/assets/130631128/078c65a5-8392-41e9-bbe2-e3822b691ca9)

The figure below provides an overview of the annotation process. The genomic sequences are masked (grey) and transcripts (blue), proteins (green) and RNA-Seq reads and, if available in SRA, long reads transcriptomes and Cap Analysis Gene Expression (CAGE) data (orange) are aligned to the genome. If available for the organism being annotated, curated RefSeq genomic sequences are also aligned (pink). Gene model prediction based on transcript and protein alignments is then performed (brown). The best models are selected among the RefSeq and the predicted models, named and accessioned (purple). Finally, the annotation products are formatted and deployed to public resources (yellow).




The genome sequence information is stored in annotation files. Some of the file formats are FASTA, GFF3, and GENBANK. There are different file formats for the representation of sequence, structure, and pathway information related to gene and protein, and the facility to select and download a particular file is available over online databases.