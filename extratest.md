
check dbsnp
```Shell
$ transvar ganno -i 'chr1:54721del' --ccds
```
```text
chr1:54721del	.	.	.
   chr1:g.54723delT/./.	inside_[intergenic_between_5'-telomere(54,721_bp)_and_OR4F5(14,370_bp_upstream)]
   CSQN=IntergenicDeletion;left_align_gDNA=g.54721delT;unaligned_gDNA=g.54721del
   T;dbsnp=rs750488165(chr1:54720CTTTCTTTCTTTCTTTCT>C),rs373430935(chr1:54720CT>
   C),rs765718081(chr1:54720CTTTCT>C)
```

check dbsnp
```Shell
$ transvar ganno -i 'chr1:1066952_1066953AT>GC' --ccds
```
```text
chr1:1066952_1066953AT>GC	.	.	.
   chr1:g.1066952_1066953delinsGC/./.	inside_[intergenic_between_C1ORF159(40,029_bp_upstream)_and_TTLL10(47,643_bp_upstream)]
   CSQN=IntergenicBlockSubstitution;dbsnp=rs34955020(chr1:1066951CAT>CGC)
```

deletion + snv
```Shell
$ transvar ganno --ccds -i 'chr20:g.645097_645111GGGCGTACCCTGGAG>GGGCTACCCAGGAG' --haplotype
```
```text
chr20:g.645097_645111GGGCGTACCCTGGAG>GGGCTACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645101delG/c.138delC/p.Y46*fs*1	inside_[cds_in_exon_2]
   CSQN=Frameshift;left_align_gDNA=g.645101delG;unaligned_gDNA=g.645101delG;left
   _align_cDNA=c.138delC;unalign_cDNA=c.138delC;source=CCDS
chr20:g.645097_645111GGGCGTACCCTGGAG>GGGCTACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645107T>A/c.134-2A>T/.	inside_[intron_between_exon_1_and_2]
   CSQN=SpliceAcceptorSNV;Acceptor_splice_site_of_exon_1_at_chr20:645106;source=
   CCDS
```

insertion + snv
```Shell
$ transvar ganno --ccds -i 'chr20:g.645097_645111GGGCGTACCCTGGAG>GGGCGATACCCAGGAG' --haplotype
```
```text
chr20:g.645097_645111GGGCGTACCCTGGAG>GGGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645101_645102insA/c.137_138insT/p.A47Rfs*350	inside_[cds_in_exon_2]
   CSQN=Frameshift;left_align_gDNA=g.645101_645102insA;unalign_gDNA=g.645101_645
   102insA;insertion_gDNA=A;left_align_cDNA=c.137_138insT;unalign_cDNA=c.137_138
   insT;insertion_cDNA=T;source=CCDS
chr20:g.645097_645111GGGCGTACCCTGGAG>GGGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645107T>A/c.134-2A>T/.	inside_[intron_between_exon_1_and_2]
   CSQN=SpliceAcceptorSNV;Acceptor_splice_site_of_exon_1_at_chr20:645106;source=
   CCDS
```

snv + snv
```Shell
$ transvar ganno --ccds -i 'chr20:g.645097_645111GGGCGTACCCTGGAG>GTGCGTACCCAGGAG' --haplotype
```
```text
chr20:g.645097_645111GGGCGTACCCTGGAG>GTGCGTACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645098G>T/c.141C>A/p.A47A	inside_[cds_in_exon_2]
   CSQN=Synonymous;codon_pos=645098-645099-645100;ref_codon_seq=GCC;source=CCDS
chr20:g.645097_645111GGGCGTACCCTGGAG>GTGCGTACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645107T>A/c.134-2A>T/.	inside_[intron_between_exon_1_and_2]
   CSQN=SpliceAcceptorSNV;Acceptor_splice_site_of_exon_1_at_chr20:645106;source=
   CCDS
```

snv + insertion + snv
```Shell
$ transvar ganno --ccds -i 'chr20:g.645097_645111GGGCGTACCCTGGAG>GTGCGATACCCAGGAG' --haplotype
```
```text
chr20:g.645097_645111GGGCGTACCCTGGAG>GTGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645098G>T/c.141C>A/p.A47A	inside_[cds_in_exon_2]
   CSQN=Synonymous;codon_pos=645098-645099-645100;ref_codon_seq=GCC;source=CCDS
chr20:g.645097_645111GGGCGTACCCTGGAG>GTGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645101_645102insA/c.137_138insT/p.A47Rfs*350	inside_[cds_in_exon_2]
   CSQN=Frameshift;left_align_gDNA=g.645101_645102insA;unalign_gDNA=g.645101_645
   102insA;insertion_gDNA=A;left_align_cDNA=c.137_138insT;unalign_cDNA=c.137_138
   insT;insertion_cDNA=T;source=CCDS
chr20:g.645097_645111GGGCGTACCCTGGAG>GTGCGATACCCAGGAG	CCDS13006 (protein_coding)	SCRT2	-
   chr20:g.645107T>A/c.134-2A>T/.	inside_[intron_between_exon_1_and_2]
   CSQN=SpliceAcceptorSNV;Acceptor_splice_site_of_exon_1_at_chr20:645106;source=
   CCDS
```

