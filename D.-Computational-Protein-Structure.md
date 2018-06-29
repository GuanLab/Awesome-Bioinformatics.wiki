**# D. COMPUTATIONAL PROTEIN STRUCTURE**

**## "The Essentials" in Computational Protein Structure**
1. J. U. Bowie, R. Luthy, D. Eisenberg. A method to identify protein sequences that fold into a known three-dimensional structure. Science. (1991) 253:164-170. http://science.sciencemag.org/content/253/5016/164.

   >Where "threading" was coined

   >The inverse protein folding problem, the problem of finding which amino acid sequences fold into a known three-dimensional (3D) structure, can be effectively attacked by finding sequences that are most compatible with the environments of the residues in the 3D structure. The environments are described by: (i) the area of the residue buried in the protein and inaccessible to solvent; (ii) the fraction of side-chain area that is covered by polar atoms (O and N); and (iii) the local secondary structure. Examples of this 3D profile method are presented for four families of proteins: the globins, cyclic AMP (adenosine 3',5'-monophosphate) receptor-like proteins, the periplasmic binding proteins, and the actins. This method is able to detect the structural similarity of the actins and 70- kilodalton heat shock proteins, even though these protein families share no detectable sequence similarity.

1. M. O. Dayhoff , R. M. Schwartz. Chapter 22: A model of evolutionary change in proteins (1978). in Atlas of Protein Sequence and Structure. http://chagall.med.cornell.edu/BioinfoCourse/PDFs/Lecture2/Dayhoff1978.pdf.

   >In the eight years since we last examined the amino acid exchanges seen in closely related proteins, the information has doubled in quantity and comes from a much wider variety of protein types. The matrices derived from these data that describe the amino acid replacement probabilities between two sequences at various evolutionary distances are more accurate and the scoring matrix that is derived is more sensitive in detecting distant relationships than the one that we previously derived. The method used in this chapter is essentially the same as that described in the Atlas, Volume 34 and Volume 5.

   1. [next one to be replaced and turn into extended reading， being suggested to remove]
   1. [Extended Reading] Henikoff, S.; Henikoff, J.G. (1992). "Amino Acid Substitution Matrices from Protein Blocks". PNAS. 89 (22): 10915–10919. doi:10.1073/pnas.89.22.10915. PMC 50453 . PMID 1438297. The BLOSUM matrix. https://www.ncbi.nlm.nih.gov/pubmed/1438297.

      >Methods for alignment of protein sequences typically measure similarity by using a substitution matrix with scores for all possible exchanges of one amino acid with another. The most widely used matrices are based on the Dayhoff model of evolutionary rates. Using a different approach, we have derived substitution matrices from about 2000 blocks of aligned sequence segments characterizing more than 500 groups of related proteins. This led to marked improvements in alignments and in searches using queries from each of the groups.

**## "The Popular" in Computational Protein Structure**
1. A. Sali, T.L. Blundell. Comparative protein modelling by satisfaction of spatial restraints. J. Mol. Biol. 234, 779-815, 1993. https://www.ncbi.nlm.nih.gov/pubmed/8254673.

   >The most popular ‘homology modeller’

   >We describe a comparative protein modelling method designed to find the most probable structure for a sequence given its alignment with related structures. The three-dimensional (3D) model is obtained by optimally satisfying spatial restraints derived from the alignment and expressed as probability density functions (pdfs) for the features restrained. The optimization procedure is a variable target function method that applies the conjugate gradients algorithm to positions of all non-hydrogen atoms. The method is automated and is illustrated by the modelling of trypsin from two other serine proteinases.

1. Söding, Johannes. "Protein homology detection by HMM–HMM comparison." Bioinformatics 21.7 (2004): 951-960. https://www.ncbi.nlm.nih.gov/pubmed/15531603.

   >The most popular threading program

   >Protein homology detection and sequence alignment are at the basis of protein structure prediction, function prediction and evolution. We have generalized the alignment of protein sequences with a profile hidden Markov model (HMM) to the case of pairwise alignment of profile HMMs. We present a method for detecting distant homologous relationships between proteins based on this approach. The method (HHsearch) is benchmarked together with BLAST, PSI-BLAST, HMMER and the profile-profile comparison tools PROF_SIM and COMPASS, in an all-against-all comparison of a database of 3691 protein domains from SCOP 1.63 with pairwise sequence identities below 20%. Concluding results show that HHsearch is more sensitive, has higher alignment quality, and is faster than the other profile-profile comparison tools.

   1. [To add: the HMM reference paper (optional reading)]
   1. [to add: honig’s work]

**## "The Best" in Computational Protein Structure**
1. Jianyi Yang, Renxiang Yan, Ambrish Roy, Dong Xu, Jonathan Poisson, Yang Zhang.  The I-TASSER Suite: Protein structure and function prediction. Nature Methods, 12: 7-8 (2015). https://www.nature.com/articles/nmeth.3213.

   >CASP8-CASP12 winner

      1. [Extended Reading] Zhang, Chengxin, et al. "Template‐based and free modeling of I‐TASSER and QUARK pipelines using predicted contact maps in CASP12." Proteins: Structure, Function, and Bioinformatics (2017). https://www.semanticscholar.org/paper/Template-based-and-free-modeling-of-I-TASSER-and-in-Zhang-Mortuza/17c8828f275a6b9b128081530f081c3505c9aa23.

         >Summary of I-TASSER and QUARK 

1. Ovchinnikov, Sergey, et al. "Protein structure prediction using Rosetta in CASP12." Proteins: Structure, Function, and Bioinformatics (2017). https://www.ncbi.nlm.nih.gov/pubmed/28940798. [if replace with original publication]

   >This is THE Rosetta (CASP12 winner).

1. Nicholas A. Marze, Jeliazko R. Jeliazkov, Shourya S. Roy Burman, Scott E. Boyken, Frank DiMaio, Jeffrey J. Gray. Modeling oblong proteins and water-mediated interfaces with RosettaDock in CAPRI rounds 28–35. Proteins: Structure, Function, and Bioinformatics. Volume 85, Issue 3, pages 479–486, March 2017. https://www.ncbi.nlm.nih.gov/pubmed/27667482.

   >Best docking and what is missing currently.