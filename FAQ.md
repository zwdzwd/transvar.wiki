## How to use VCF as input?

TransVar can take VCF as input when annotating from genomic level.
```
#!bash
transvar ganno --vcf ALL.wgs.phase1_release_v3.20101123.snps_indel_sv.sites.vcf.gz --ccds
# or
transvar ganno --vcf demo.1kg.vcf --ccds
```

## How to automatically decompose a haplotype into multiple mutations?

TransVar performs local alignment to allow long haplotype to be decomposed into multiple mutations.

```
#!bash
$ transvar ganno --ccds -i 'chr20:g.645097_645111delinsGTGCGATACCCAGGAG' --haplotype
```
leads to 2 snv and one insertion
```
chr20:g.645097_645111delinsGTGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645098G>T/c.141C>A/p.A47A	cds_in_exon_2
   synonymous;codon_pos=645098-645099-645100;ref_codon_seq=GCC;source=CCDS
chr20:g.645097_645111delinsGTGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645101_645102insA/c.137_138insT/p.A47Rfs*350	cds_in_exon_2
   left_align_gDNA=g.645101_645102insA;unalign_gDNA=g.645101_645102insA;insertio
   n_gDNA=A;left_align_cDNA=c.137_138insT;unalign_cDNA=c.137_138insT;insertion_c
   DNA=T;source=CCDS
chr20:g.645097_645111delinsGTGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645107T>A/c.134-2A>T/.	intron_between_exon_1_and_2
   acceptor_splice_site_of_exon_1_at_chr20:645106;source=CCDS
```

## How to use 3-letter code instead of 1-letter code for protein?

TransVar automatically infer whether the input is a 3-letter code or 1-letter code.
The output is default to 1-letter code. But can be switched to 3-letter code through the `--aa3` option.
For example,
```bash
$ transvar panno --ccds -i 'PIK3CA:p.Glu545Lys' --aa3
```
```
PIK3CA:p.Glu545Lys	CCDS43171 (protein_coding)	PIK3CA	+
   chr3:g.178936091G>A/c.1633G>A/p.Glu545Lys	cds_in_exon_9
   reference_codon=GAG;candidate_codons=AAG,AAA;candidate_mnv_variants=chr3:g.17
   8936091_178936093delGAGinsAAA;dbsnp=rs104886003(chr3:178936091G>A);missense;s
   ource=CCDS
```

## How can I let TransVar output sequence context?

The option `--aacontext 5` output +/- 5bp protein sequence context.
```bash
$ transvar ganno -i 'chr17:7577124' --ccds --aacontext 5
```
```
chr17:7577124	CCDS11118 (protein_coding)	TP53	-
   chr17:g.7577124C>/c.814G>/p.V272	cds_in_exon_7
   is_gene_body;aacontext=RNSFE[V]RVCAC;codon_pos=7577122-7577123-7577124;source
   =CCDS
chr17:7577124	CCDS45605 (protein_coding)	TP53	-
   chr17:g.7577124C>/c.814G>/p.V272	cds_in_exon_7
   is_gene_body;aacontext=RNSFE[V]RVCAC;codon_pos=7577122-7577123-7577124;source
   =CCDS
chr17:7577124	CCDS45606 (protein_coding)	TP53	-
   chr17:g.7577124C>/c.814G>/p.V272	cds_in_exon_7
   is_gene_body;aacontext=RNSFE[V]RVCAC;codon_pos=7577122-7577123-7577124;source
   =CCDS
```
shows the protein sequence context in the aacontext tag.

## How to report results in one line for each query?

Use `--oneline` option. This separates the outputs from each transcript by '|||'.

## I got 'gene_not_recognized', what's wrong?

Most likely you forgot to specify a transcipt definition such as `--ccds` or `--ensembl`. Sometimes there are non-canonical names for genes, this can be fixed through the `--alias` option and specify an alias table. TransVar comes with alias table from UCSC knownGene.

## Does TransVar support alternative format for MNV such as `c.508_509CC>TT`?

Yes, but only in input. For example, `c.508_509CC>TT`
```bash
$ transvar canno --ccds -i 'A1CF:c.508_509CC>TT'
```
```
A1CF:c.508_509CC>TT	CCDS7241 (protein_coding)	A1CF	-
   chr10:g.52595929_52595930delinsAA/c.508_509delinsTT/p.P170L	inside_[cds_in_exon_4]
   codon_cDNA=508-509-510;source=CCDS
A1CF:c.508_509CC>TT	CCDS7242 (protein_coding)	A1CF	-
   chr10:g.52595929_52595930delinsAA/c.508_509delinsTT/p.P170L	inside_[cds_in_exon_4]
   codon_cDNA=508-509-510;source=CCDS
```

## Does TransVar support relaxed input without 'g.', 'c.' and 'p.'?

Yes, the 'g.', 'c.' and 'p.' are optional in the input. For example, `12:109702119insACC` is equally acceptable as `chr12:g.109702119_109702120insACC`. TransVar also accepts '>' in denoting MNV. E.g., `c.113G>TACTAGC` can be used in place of `c.113delGinsTACTAGC`. This is common in some database such as COSMIC.

## When I annotate a variant for protein identifier, why would I end up getting results in another variant type?

TransVar follows in full the HGVS nomenclature while annotating protein level mutation identifiers. For example, a out-of-phase, in frame insertion, `ACIN1:c.1930_1931insATTCAC` will be annotated with `p.S643_R644insHS` rather than `R644delinsHSR`. Protein level mutation will be generated as if no nucleotide mutation information exists.
