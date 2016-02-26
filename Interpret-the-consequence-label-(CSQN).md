For each genetic variant, TransVar assigns a consequence label with `CSQN` tag. The consequence label sometimes explains the behaviour of the output, e.g., the missing of protein level representation due to the loss of splice site.

The consequence label is in the following alphabet:

| label | interpretation |
|-------|----------------|
| Missense | single or multiple amino acid substitution to protein-coding gene |
| Nonsense | introduction of stop codon by single, multiple amino acid substitution or in-frame insertion |
|---|---|
| CdsStartLoss | Loss of coding start |
| CdsStopLoss | Loss of coding stop |
| CdsStartGain | Gain of coding start |
| CdsStopGain | Gain of coding stop |
|---|---|
| Frameshift | frameshift mutation to a protein-coding gene |
| InFrameDeletion | in-frame deletion to a protein-coding gene |
| InFrameInsertion | in-frame insertion to a protein-coding gene |
|---|---|
| IntronicSNV | Intronic single nucleotide variation |
| IntronicDeletion | Intronic deletion |
| IntronicInsertion | Intronic insertion |
| IntronicBlockSubstitution | Intronic block substitution |
|---|---|
| IntergenicSNV | Intergenic single nucleotide variation |
| IntergenicDeletion | Intergenic deletion |
| IntergenicInsertion | Intergenic insertion |
| IntergenicBlockSubstitution | Intergenic block substitution |
|---|---|
| SpliceDonorDeletion | deletion occurs to splice donor |
| SpliceAcceptorDeletion | deletion occurs to splice acceptor |
| SpliceDonorSNV | single-nucleotide variation at splice donor |
| SpliceAcceptorSNV | single-nucleotide variation at splice acceptor |
| SpliceDonorBlockSubstitution | block substitution occurs at splice donor |
| SpliceAcceptorBlockSubstitution | block substitution occurs at splice acceptor |
| SpliceDonorInsertion | insertion at splice donor |
| SpliceAcceptorInsertion | insertion at splice acceptor |

