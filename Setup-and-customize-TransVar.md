## Install and specify reference genome assembly

For some genome assembly (currently hg18, hg19, hg38, mm9 and mm10) we provide download via `transvar config --download_ref --refversion [reference name]`. See `transvar config -h` for all choices of `[reference name]`).
For other genome assemblies,one could download the genome and index it manually by, `transvar index --reference [fasta]`. Under the hood, TransVar uses the `samtools faidx`. So one could use any existing faidx indices without a glitch.
Once downloaded and indexed, the genome can be used through the "--reference" option followed by path to the genome.

To set the default location of genome file for a reference version, say, to ./hg19.fa,
```bash
transvar config -k reference -v ./hg19.fa --refversion hg19
```
will create in transvar.cfg an entry
```text
[hg19]
reference = hg19.fa
```
so that there is no need to specify the location of reference on subsequent usages.

## Install and specify transcript annotations

TransVar provides automatic download of transcript annotations. E.g., `transvar config --download_anno --refversion hg19` will automatically download annotation from Ensembl, RefSeq etc. to `[installdir]/lib/transvar/transvar.download` directory or your local `~/.transvar.download` if the installation directory is inaccessible. See `transvar config -h` for all version names.
These will also create default mappings under the corresponding reference version section of transvar.cfg like
```text
[hg19]
ucsc = /home/wzhou1/download/hg19.ucsc.txt.gz
```

One also has the option of downloading from Ensembl collection.
```bash
transvar config --download_ensembl --refversion mus_musculus
```
Without specifying the refversion, user will be prompted a collection of options to choose from.

## View current configuration

One can read the transvar.cfg file for the information. Alternatively one may run
```bash
transvar current
```
which returns information about the setup regarding to the current reference selection, including the location of the reference file and database file.
```text
Current reference version: mm10
reference: /home/wzhou/genomes_link/mm10/mm10.fa
Available databases:
refseq: /home/wzhou/tools/transvar/transvar/transvar.download/mm10.refseq.gff.gz
ccds: /home/wzhou/tools/transvar/transvar/transvar.download/mm10.ccds.txt
ensembl: /home/wzhou/tools/transvar/transvar/transvar.download/mm10.ensembl.gtf.gz
```
specifying `--refversion` displays the information under that reference version (without changing the default reference version setup).

## Batch processing

For all mutation types, one can batch process a list of mutation identifiers with optional transcript id to constraint the search. Take SNV for example,
```bash
transvar panno -l example/input_table -g 1 -m 5 -t 2 --ensembl -o 2,3,4
```
As suggested by the command, TransVar takes as input the 1st column as gene and 4th column as identifier. The 2nd column will be used as the transcript id from Ensembl to constrain the alternative identifier search. The 2nd, 3rd and 5th columns are chosen to be output as a validation of TransVar's performance.

Input:
```text
ADAMTSL3        ENST00000286744 15:84442328     c.243G>A        p.W81*  Nonsense
ADAMTSL3        ENST00000286744 15:84442326     c.241T>C        p.W81R  Missense
ADAMTSL4        ENST00000369038 1:150530513     c.2270G>A       p.G757D Missense
ADCY2   ENST00000338316 5:7802364       c.2662G>A       p.V888I Missense
ADCY2   ENST00000338316 5:7802365       c.2663T>C       p.V888A Missense
```
Output:
```text
ENST00000286744|15:84442328|c.243G>A	ENST00000286744 (protein_coding)	ADAMTSL3	+
   chr15:g.84442327G>A/c.242G>A/p.W81*	cds_in_exon_4
   reference_codon=TGG;candidate_codons=TAA,TAG,TGA;candidate_snv_variants=chr15
   :g.84442328G>A;candidate_mnv_variants=chr15:g.84442327_84442328delGGinsAA;mis
   sense;aliases=ENSP00000286744;source=Ensembl
ENST00000286744|15:84442326|c.241T>C	ENST00000286744 (protein_coding)	ADAMTSL3	+
   chr15:g.84442326T>A/c.241T>A/p.W81R	cds_in_exon_4
   reference_codon=TGG;candidate_codons=AGG,AGA,CGA,CGC,CGG,CGT;candidate_snv_va
   riants=chr15:g.84442326T>C;candidate_mnv_variants=chr15:g.84442326_84442328de
   lTGGinsAGA,chr15:g.84442326_84442328delTGGinsCGA,chr15:g.84442326_84442328del
   TGGinsCGC,chr15:g.84442326_84442328delTGGinsCGT;missense;aliases=ENSP00000286
   744;source=Ensembl
ENST00000369038|1:150530513|c.2270G>A	ENST00000369038 (protein_coding)	ADAMTSL4	+
   chr1:g.150530513G>A/c.2270G>A/p.G757D	cds_in_exon_12
   reference_codon=GGT;candidate_codons=GAC,GAT;candidate_mnv_variants=chr1:g.15
   0530513_150530514delGTinsAC;missense;aliases=ENSP00000358034;source=Ensembl
ENST00000338316|5:7802364|c.2662G>A	ENST00000338316 (protein_coding)	ADCY2	+
   chr5:g.7802364G>A/c.2662G>A/p.V888I	cds_in_exon_21
   reference_codon=GTC;candidate_codons=ATC,ATA,ATT;candidate_mnv_variants=chr5:
   g.7802364_7802366delGTCinsATA,chr5:g.7802364_7802366delGTCinsATT;missense;ali
   ases=ENSP00000342952;source=Ensembl
ENST00000338316|5:7802365|c.2663T>C	ENST00000338316 (protein_coding)	ADCY2	+
   chr5:g.7802365T>C/c.2663T>C/p.V888A	cds_in_exon_21
   reference_codon=GTC;candidate_codons=GCA,GCC,GCG,GCT;candidate_mnv_variants=c
   hr5:g.7802365_7802366delTCinsCA,chr5:g.7802365_7802366delTCinsCG,chr5:g.78023
   65_7802366delTCinsCT;missense;aliases=ENSP00000342952;source=Ensembl
```

## [[Use Additional Resources]]