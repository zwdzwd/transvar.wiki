For each genetic variant, TransVar assigns a consequence label with `CSQN` tag. The consequence label sometimes explains the behaviour of the output, e.g., the missing of protein level representation due to the loss of splice site.

The consequence label is in the following alphabet:

| label | interpretation |
|-------|----------------|
| Synonymous | variation in protein-coding sequence results in the same protein sequence |
| Missense | Single or multiple amino acid substitution to protein-coding gene |
| Nonsense | Introduction of stop codon by single, multiple amino acid substitution or in-frame insertion |
|--- Coding Start/Stop ---|-----|
| CdsStartLoss | Loss of coding start |
| CdsStopLoss | Loss of coding stop |
|--- Coding Insertion/Deletion ---|-----|
| Frameshift | frameshift mutation to a protein-coding gene |
| InFrameDeletion | in-frame deletion to a protein-coding gene |
| InFrameInsertion | in-frame insertion to a protein-coding gene |
|--- Intronic ---|-----|
| IntronicSNV | Intronic single nucleotide variation |
| IntronicDeletion | Intronic deletion |
| IntronicInsertion | Intronic insertion |
| IntronicBlockSubstitution | Intronic block substitution |
|--- Intergenic ---|-----|
| IntergenicSNV | Intergenic single nucleotide variation |
| IntergenicDeletion | Intergenic deletion |
| IntergenicInsertion | Intergenic insertion |
| IntergenicBlockSubstitution | Intergenic block substitution |
|--- Splice site ---|-----|
| SpliceDonorDeletion | deletion occurs to splice donor |
| SpliceAcceptorDeletion | deletion occurs to splice acceptor |
| SpliceDonorSNV | single-nucleotide variation at splice donor |
| SpliceAcceptorSNV | single-nucleotide variation at splice acceptor |
| SpliceDonorBlockSubstitution | block substitution occurs at splice donor |
| SpliceAcceptorBlockSubstitution | block substitution occurs at splice acceptor |
| SpliceDonorInsertion | insertion at splice donor |
| SpliceAcceptorInsertion | insertion at splice acceptor |

