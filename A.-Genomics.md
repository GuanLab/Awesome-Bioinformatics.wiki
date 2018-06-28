**A. Genomics**

**"The Essentials" in Genomics**
1. Lipman, DJ; Pearson, WR (1985). "Rapid and sensitive protein similarity searches". Science. 227 (4693): 1435–41. doi:10.1126/science.2983426. PMID 2983426. https://www.ncbi.nlm.nih.gov/pubmed/2983426

   >The FASTA paper. 

   >An algorithm that searches for similarities between newly determined amino acid sequences and previously known amino acid sequences allows for more efficient protein database searches in for scientists.  The algorithm finds regions of similar sequence and scores them based upon how much they resemble each other using an amino acid replacability matrix. A higher matrix score indicates amino acid replacements which occur more often during evolution. The implementation of this algorithm into microcomputers will allow sensitive protein database searches to become a routine procedure for molecular biologists.

      1. [Extended Reading] The BLAST paper: Altschul SF, Gish W, Miller W, Myers EW, Lipman DJ. 1990. Basic local alignment search tool. J Mol Biol. 1990 Oct 5;215(3):403-10. https://www.ncbi.nlm.nih.gov/pubmed/2231712

         >BLAST, or basic local alignment search tool, is a new approach to rapid sequence comparison. It directly estimates alignments that optimize the maximal segment pair (MSP) score, and this method is very "simple and robust." BLAST is flexible in that it can be applied to several different contexts and in many different ways. In comparison to existing sequence comparison tools that have similar sensitivity, BLAST is an order of magnitude faster.

      1. [Extended Reading] Karlin, S. & Altschul, S.F. (1990) "Methods for assessing the statistical significance of molecular sequence features by using general scoring schemes." Proc. Natl. Acad. Sci. USA 87:2264-2268. https://www.ncbi.nlm.nih.gov/pubmed/2315319

         >An unusual pattern in a nucleic acid or protein sequence or a region of strong similarity shared by two or more sequences may have biological significance. It is therefore desirable to know whether such a pattern can have arisen simply by chance. To identify interesting sequence patterns, appropriate scoring values can be assigned to the individual residues of a single sequence or to sets of residues when several sequences are compared. Using an appropriate random model, we present a theory that provides precise numerical formulas for assessing the statistical significance of any region with high aggregate score. 

      1. [Extended Reading] Needleman and Wunsch

1. Bailey TL, Elkan C. 1994. Fitting a mixture model by expectation maximization to discover motifs in biopolymers. Proc Int Conf Intell Syst Mol Biol. 1994;2:28-36. https://www.ncbi.nlm.nih.gov/pubmed/?term=Fitting+a+mixture+model+by+expectation+maximization+to+discover+motifs+in+biopolymers [next to remove from essential]

   >MEME, the first motif discovery.

   >The algorithm described in this paper discovers one or more motifs in a collection of DNA or protein sequences by using the technique of expectation maximization to fit a two-component finite mixture model to the set of sequences. Multiple motifs are found by fitting a mixture model to the data, probabilistically erasing the occurrences of the motif thus found, and repeating the process to find successive motifs. The algorithm estimates how many times each motif occurs in each sequence in the dataset and outputs an alignment of the occurrences of the motif. The algorithm is capable of discovering several different motifs with differing numbers of occurrences in a single dataset.
 
      1. [Extended Reading] P. Dempster, N. M. Laird and D. B. Rubin. 1977. Maximum Likelihood from Incomplete Data via the EM Algorithm. Journal of the Royal Statistical Society. Series B (Methodological) Vol. 39, No. 1 (1977), pp. 1-38. http://web.mit.edu/6.435/www/Dempster77.pdf

         >The founding father of the mostly used method --EM-- in biostatistics.

         >A broadly applicable algorithm for computing maximum likelihood estimates from incomplete data is presented at various levels of generality. Theory showing the monotone behaviour of the likelihood and convergence of the algorithm is derived. Many examples are sketched, including missing value situations, applications to grouped, censored or truncated data, finite mixture models, variance component estimation, hyperparameter estimation, iteratively reweighted least squares and factor analysis.

**##"The Popular" in Genomics**
1. Trapnell C, Williams B, Pertea G, Mortazavi AGK, van Baren M, Salzberg S, Wold B, Pachter L: Transcript assembly and quantification by RNA-Seq reveals unannotated transcripts and isoform switching during cell differentiation. Nature Biotechnology. 2010, 28: 511-515. 10.1038/nbt.1621. https://www.nature.com/articles/nbt.1621.
   
   >First -seq alignment.

   >High-throughput mRNA sequencing (RNA-Seq) promises simultaneous transcript discovery and abundance estimation. However, this would require algorithms that are not restricted by prior gene annotations and that account for alternative transcription and splicing. Here we introduce such algorithms in an open-source software program called Cufflinks. After thorough testing of Cufflinks, the results suggest that Cufflinks can illuminate the substantial regulatory flexibility and complexity in even this well-studied model of muscle development and that it can improve transcriptome-based genome annotation.

1. Ernst J, Kellis M. ChromHMM: automating chromatin-state discovery and characterization. 2012. Nat Methods. 2012 Feb 28;9(3):215-6. doi: 10.1038/nmeth.1906. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3577932/.

   >Popular software among biologist for doing clustering on chromosomes.

   >ChromHMM is an automated computational system for learning chromatin states, characterizing their biological functions and correlations with large-scale functional datasets, and visualizing the resulting genome-wide maps of chromatin state annotations. The computational challenge of learning chromatin state models from large numbers of chromatin modification datasets in multiple cell types requires extensive bioinformatics expertise, and this made chromatin state annotation rather inaccessible to the public. ChromHMM was created to address this issue, and now chromatin state annotation can be understood by a larger audience.
   
      1. [Extended Reading] HMM

1. Alexandrov LB, Nik-Zainal S, Wedge DC, Aparicio SA, Behjati S, Biankin AV, Bignell GR, Bolli N, Borg A, Børresen-Dale AL, Boyault S, Burkhardt B, Butler AP, Caldas C, Davies HR, Desmedt C, Eils R, Eyfjörd JE, Foekens JA, Greaves M, Hosoda F, Hutter B, Ilicic T, Imbeaud S, Imielinski M, Jäger N, Jones DT, Jones D, Knappskog S, Kool M, Lakhani SR, López-Otín C, Martin S, Munshi NC, Nakamura H, Northcott PA, Pajic M, Papaemmanuil E, Paradiso A, Pearson JV, Puente XS, Raine K, Ramakrishna M, Richardson AL, Richter J, Rosenstiel P, Schlesner M, Schumacher TN, Span PN, Teague JW, Totoki Y, Tutt AN, Valdés-Mas R, van Buuren MM, van 't Veer L, Vincent-Salomon A, Waddell N, Yates LR; Australian Pancreatic Cancer Genome Initiative; ICGC Breast Cancer Consortium; ICGC MMML-Seq Consortium; ICGC PedBrain, Zucman-Rossi J, Futreal PA, McDermott U, Lichter P, Meyerson M, Grimmond SM, Siebert R, Campo E, Shibata T, Pfister SM, Campbell PJ, Stratton MR.  Signatures of mutational processes in human cancer. Nature. 2013 Aug 22;500(7463):415-21. doi: 10.1038/nature12477. Epub 2013 Aug 14. https://www.nature.com/articles/nature12477.

   >The only paper being recommended by >3 independent people so far, so it is in.

   >All cancers are caused by somatic mutations; however, understanding of the biological processes generating these mutations is limited. The catalogue of somatic mutations from a cancer genome bears the signatures of the mutational processes that have been operative. Here we analysed 4,938,362 mutations from 7,042 cancers and extracted more than 20 distinct mutational signatures. The results reveal the diversity of mutational processes underlying the development of cancer, with potential implications for understanding of cancer aetiology, prevention and therapy.
   
   1. [Extended Reading] 

1. Nik-Zainal S, Van Loo P, Wedge DC, Alexandrov LB, Greenman CD, Lau KW, Raine K, Jones D, Marshall J, Ramakrishna M, Shlien A, Cooke SL, Hinton J, Menzies A, Stebbings LA, Leroy C, Jia M, Rance R, Mudie LJ, Gamble SJ, Stephens PJ, McLaren S, Tarpey PS, Papaemmanuil E, Davies HR, Varela I, McBride DJ, Bignell GR, Leung K, Butler AP, Teague JW, Martin S, Jönsson G, Mariani O, Boyault S, Miron P, Fatima A, Langerød A, Aparicio SA, Tutt A, Sieuwerts AM, Borg Å, Thomas G, Salomon AV, Richardson AL, Børresen-Dale AL, Futreal PA, Stratton MR, Campbell PJ; Breast Cancer Working Group of the International Cancer Genome Consortium. The life history of 21 breast cancers. Cell. 2012 May 25;149(5):994-1007. doi: 10.1016/j.cell.2012.04.023. Epub 2012 May 17. https://www.cell.com/abstract/S0092-8674%2812%2900527-2.

   >Starting ‘tumor heterogeneity’ by genomics. [all tumor heterogeneity related work goes here]

   >Cancer evolves dynamically as clonal expansions supersede one another driven by shifting selective pressures, mutational processes, and disrupted cancer genes. These processes mark the genome, such that a cancer's life history is encrypted in the somatic mutations present. We developed algorithms to decipher this narrative and applied them to 21 breast cancers. The highlights and results are discussed in this paper.
   
1. Michael S. Lawrence, Petar Stojanov[…] Gad Getz.  Mutational heterogeneity in cancer and the search for new cancer-associated genes. Nature volume499, pages214–218 (11 July 2013) doi:10.1038/nature12213. https://www.ncbi.nlm.nih.gov/pubmed/23770567.

   >Landmark tumor heterogeneity and cancer gene identification.
   
   >Major international projects are underway that are aimed at creating a comprehensive catalogue of all the genes responsible for the initiation and progression of cancer. These studies involve the sequencing of matched tumour-normal samples followed by mathematical analysis to identify those genes in which mutations occur more frequently than expected by random chance. Here we describe a fundamental problem with cancer genome studies: as the sample size increases, the list of putatively significant genes produced by current analytical methods burgeons into the hundreds. The list includes many implausible genes (such as those encoding olfactory receptors and the muscle protein titin), suggesting extensive false-positive findings that overshadow true driver events. We show that this problem stems largely from mutational heterogeneity and provide a novel analytical methodology, MutSigCV, for resolving the problem. 

   1. [Extended Reading] Large-scale identification, mapping, and genotyping of single-nucleotide polymorphisms in the human genome. DG Wang, JB Fan, CJ Siao, A Berno, P Young, R Sapolsky, G Ghandour, ...Science 280 (5366), 1077-1082. https://www.ncbi.nlm.nih.gov/pubmed/9582121.

      >Single-nucleotide polymorphisms (SNPs) are the most frequent type of variation in the human genome, and they provide powerful tools for a variety of medical genetic studies. In a large-scale survey for SNPs, 2.3 megabases of human genomic DNA was examined by a combination of gel-based sequencing and high-density variation-detection DNA chips. A total of 3241 candidate SNPs were identified, and a genetic map was constructed showing the location of 2227 of these SNPs. Prototype genotyping chips were developed that allow simultaneous genotyping of 500 SNPs. The results provide a characterization of human diversity at the nucleotide level and demonstrate the feasibility of large-scale identification of human SNPs.

   1. [Extended Reading] Discovery and saturation analysis of cancer genes across 21 tumour types. Lawrence MS, Stojanov P, Mermel CH, Robinson JT, Garraway LA, Golub TR, Meyerson M, Gabriel SB,Lander ES, Getz G. Nature. 2014 Jan 23; 505(7484):495-501. https://www.ncbi.nlm.nih.gov/pubmed/24390350.

      >Tumor mutations saturate as you sequence more.  

      >Although a few cancer genes are mutated in a high proportion of tumours of a given type (>20%), most are mutated at intermediate frequencies (2-20%). To explore the feasibility of creating a comprehensive catalogue of cancer genes, we analysed somatic point mutations in exome sequences from 4,742 human cancers and their matched normal-tissue samples across 21 cancer types. We found that large-scale genomic analysis can identify nearly all known cancer genes in these tumour types, and down-sampling analysis indicates that larger sample sizes will reveal many more genes mutated at clinically important frequencies. We estimate that near-saturation may be achieved with 600-5,000 samples per tumour type, depending on background mutation frequency. The results may help to guide the next stage of cancer genomics.
   
1. Alipanahi B, Delong A, Weirauch MT, Frey BJ.  2015 Predicting the sequence specificities of DNA- and RNA-binding proteins by deep learning. Nat Biotechnol. 2015 Aug;33(8):831-8. doi: 10.1038/nbt.3300. Epub 2015 Jul 27. https://www.nature.com/articles/nbt.3300.
   
   >First deep learning paper in genomics. 

   >Knowing the sequence specificities of DNA- and RNA-binding proteins is essential for developing models of the regulatory processes in biological systems and for identifying causal disease variants. Here we show that sequence specificities can be ascertained from experimental data with 'deep learning' techniques, which offer a scalable, flexible and unified computational approach for pattern discovery. Using a diverse array of experimental data and evaluation metrics, we find that deep learning outperforms other state-of-the-art methods, even when training on in vitro data and testing on in vivo data. We call this approach DeepBind and have built a stand-alone software tool that is fully automatic and handles millions of sequences per experiment. Specificities determined by DeepBind are readily visualized as a weighted ensemble of position weight matrices or as a 'mutation map' that indicates how variations affect binding within a specific sequence.

   1. [Extended Reading]: Zhou J, Troyanskaya O.  2015. Predicting effects of noncoding variants with deep learning-based sequence model. Nat Methods. 2015 Oct;12(10):931-4. doi: 10.1038/nmeth.3547. Epub 2015 Aug 24. https://www.ncbi.nlm.nih.gov/pubmed/26301843.

      >Almost same time publication to the listed paper. 

      >Identifying functional effects of noncoding variants is a major challenge in human genetics. To predict the noncoding-variant effects de novo from sequence, we developed a deep learning-based algorithmic framework, DeepSEA (http://deepsea.princeton.edu/), that directly learns a regulatory sequence code from large-scale chromatin-profiling data, enabling prediction of chromatin effects of sequence alterations with single-nucleotide sensitivity. We further used this capability to improve prioritization of functional variants including expression quantitative trait loci (eQTLs) and disease-associated variants.

1. Eran Segal , Yvonne Fondufe-Mittendorf , Lingyi Chen, AnnChristine Tha˚stro¨m , Yair Field, Irene K. Moore, Ji-Ping Z. Wang, Jonathan Widom.  A genomic code for nucleosome positioning.  Nature; London Vol. 442, Iss. 7104,  (Aug 17, 2006): 772-8. https://www.nature.com/articles/nature04979.

   >Included as a hot topic 5-10 years ago, and an interesting case analysis together with the following two pieces. 

   >Eukaryotic genomes are packaged into nucleosome particles that occlude the DNA from interacting with most DNA binding proteins. Nucleosomes have higher affinity for particular DNA sequences, reflecting the ability of the sequence to bend sharply, as required by the nucleosome structure. However, it is not known whether these sequence preferences have a significant influence on nucleosome position in vivo, and thus regulate the access of other proteins to DNA. Here we isolated nucleosome-bound sequences at high resolution from yeast and used these sequences in a new computational approach to construct and validate experimentally a nucleosome–DNA interaction model, and to predict the genome-wide organization of nucleosomes. Our results demonstrate that genomes encode an intrinsic nucleosome organization and that this intrinsic organization can explain ∼50% of the in vivo nucleosome positions, and this nucleosome positioning code may facilitate specific chromosome functions including transcription factor binding, transcription initiation, and even remodelling of the nucleosomes themselves.

   1. [Extended Reading]: Zhang Y, Moqtaderi Z, Rattner BP, Euskirchen G, Snyder M, Kadonaga JT, Liu XS, Struhl K. 2009. Intrinsic histone-DNA interactions are not the major determinant of nucleosome positions in vivo. Nat Struct Mol Biol. 2009 Aug;16(8):847-52. doi: 10.1038/nsmb.1636. Epub 2009 Jul 20. https://www.nature.com/articles/nsmb.1636.

      >We assess the role of intrinsic histone-DNA interactions by mapping nucleosomes assembled in vitro on genomic DNA. Nucleosomes strongly prefer yeast DNA over Escherichia coli DNA, indicating that the yeast genome evolved to favor nucleosome formation. Many yeast promoter and terminator regions intrinsically disfavor nucleosome formation, and nucleosomes assembled in vitro show strong rotational positioning. Notably, nucleosomes assembled in vitro have only a limited preference for specific translational positions and do not show the pattern observed in vivo. Our results argue against a genomic code for nucleosome positioning, and they suggest that the nucleosomal pattern in coding regions arises primarily from statistical positioning from a barrier near the promoter that involves some aspect of transcriptional initiation by RNA polymerase II.

   1. [Extended Reading]  Zhang Y, Moqtaderi Z, Rattner BP, Euskirchen G, Snyder M, Kadonaga JT, Liu XS, Struhl K. 2010. Evidence against a genomic code for nucleosome positioning Reply to “Nucleosome sequence preferences influence in vivo nucleosome organization”.  Nat Struct Mol Biol. 2010 Aug;17(8):920-3. https://www.nature.com/articles/nsmb0810-920.

      > CAN'T FIND ABSTRACT WILL EDIT ONCE FOUND

1. Placeholder for a single cell paper due to no even close consensus/similarity on the proposed computation work (opposite opinions).

   1. [Extended Reading] Macosko EZ, Basu A, Satija R, Nemesh J, Shekhar K, Goldman M, Tirosh I, Bialas AR, Kamitaki N, Martersteck EM, Trombetta JJ, Weitz DA, Sanes JR, Shalek AK, Regev A, McCarroll SA. Highly Parallel Genome-wide Expression Profiling of Individual Cells Using Nanoliter Droplets.Cell. 2015 May 21;161(5):1202-1214. doi: 10.1016/j.cell.2015.05.002. https://www.cell.com/abstract/S0092-8674(15)00549-8.

      >This supplementary reading was actually a consensus. First dropseq

      >Cells, the basic units of biological structure and function, vary broadly in type and state. Single-cell genomics can characterize cell identity and function, but limitations of ease and scale have prevented its broad application. Here we describe Drop-seq, a strategy for quickly profiling thousands of individual cells by separating them into nanoliter-sized aqueous droplets, associating a different barcode with each cell’s RNAs, and sequencing them all together. Drop-seq analyzes mRNA transcripts from thousands of individual cells simultaneously while remembering transcripts’ cell of origin. Drop-seq will accelerate biological discovery by enabling routine transcriptional profiling at single-cell resolution.

   1. [Extended Reading] Vallejos CA, Risso D, Scialdone A, Dudoit S, Marioni JC.  Normalizing single-cell RNA sequencing data: challenges and opportunities.  Nat Methods. 2017 Jun;14(6):565-571. doi: 10.1038/nmeth.4292. Epub 2017 May 15. https://www.nature.com/articles/nmeth.4292.
   
      >Before we actually has a conclusion of a substantial work, let us just read a summary review.

      >Single-cell transcriptomics is becoming an important component of the molecular biologist's toolkit. A critical step when analyzing data generated using this technology is normalization. However, normalization is typically performed using methods developed for bulk RNA sequencing or even microarray data, and the suitability of these methods for single-cell transcriptomics has not been assessed. We here discuss commonly used normalization approaches and illustrate how these can produce misleading results. Finally, we present alternative approaches and provide recommendations for single-cell RNA sequencing users.

1. Chen R, Mias GI, Li-Pook-Than J, Jiang L, Lam HY, Chen R, Miriami E, Karczewski KJ, Hariharan M, Dewey FE, Cheng Y, Clark MJ, Im H, Habegger L, Balasubramanian S, O'Huallachain M, Dudley JT, Hillenmeyer S, Haraksingh R, Sharon D, Euskirchen G, Lacroute P, Bettinger K, Boyle AP, Kasowski M, Grubert F, Seki S, Garcia M, Whirl-Carrillo M, Gallardo M, Blasco MA, Greenberg PL, Snyder P, Klein TE, Altman RB, Butte AJ, Ashley EA, Gerstein M, Nadeau KC, Tang H, Snyder M. Personal Omics Profiling Reveals Dynamic Molecular and Medical Phenotypes. https://www.ncbi.nlm.nih.gov/pubmed/22424236.
   
   >A landmark. Good to teach the ideas and pitfalls. 

   >Personalized medicine is expected to benefit from combining genomic information with regular monitoring of physiological states by multiple high-throughput methods. Here, we present an integrative personal omics profile (iPOP), an analysis that combines genomic, transcriptomic, proteomic, metabolomic, and autoantibody profiles from a single individual over a 14 month period. Our iPOP analysis revealed various medical risks, including type 2 diabetes, and it also uncovered extensive, dynamic changes in diverse molecular components and biological pathways across healthy and diseased conditions. Extremely high-coverage genomic and transcriptomic data, which provide the basis of our iPOP, revealed extensive heteroallelic changes during healthy and diseased states and an unexpected RNA editing mechanism. This study demonstrates that longitudinal iPOP can be used to interpret healthy and diseased states by connecting genomic information with additional dynamic omics activity.

1. Li JZ, Absher DM, Tang H, Southwick AM, Casto AM, Ramachandran S, Cann HM, Barsh GS, Feldman M, Cavalli-Sforza LL, Myers RM. Worldwide Human Relationships Inferred from Genome-Wide Patterns of Variation. Science. 2008 Feb 22;319(5866):1100-4. doi: 10.1126/science.1153717. http://science.sciencemag.org/content/319/5866/1100.full.

   >Landmark in showing SNPs reflect evolutionary history

   >Human genetic diversity is shaped by both demographic and biological factors and has fundamental implications for understanding the genetic basis of diseases. We studied 938 unrelated individuals from 51 populations of the Human Genome Diversity Panel at 650,000 common single-nucleotide polymorphism loci. Individual ancestry and population substructure were detectable with very high resolution. The relationship between haplotype heterozygosity and geography was consistent with the hypothesis of a serial founder effect with a single origin in sub-Saharan Africa. In addition, we observed a pattern of ancestral allele frequency distributions that reflects variation in population dynamics among geographic regions. This data set allows the most comprehensive characterization to date of human genetic variation. 

      1. [Extended Reading] Jakobsson M1, Scholz SW, Scheet P, Gibbs JR, VanLiere JM, Fung HC, Szpiech ZA, Degnan JH, Wang K, Guerreiro R, Bras JM, Schymick JC, Hernandez DG, Traynor BJ, Simon-Sanchez J, Matarin M, Britton A, van de Leemput J, Rafferty I, Bucan M, Cann HM, Hardy JA, Rosenberg NA, Singleton AB.  Genotype, haplotype and copy-number variation in worldwide human populations. Nature. 2008 Feb 21;451(7181):998-1003. doi: 10.1038/nature06742. https://www.nature.com/articles/nature06742.
   
         >Same idea, almost same time.

         >Genome-wide patterns of variation across individuals provide a powerful source of data for uncovering the history of migration, range expansion, and adaptation of the human species. However, high-resolution surveys of variation in genotype, haplotype and copy number have generally focused on a small number of population groups. Here we report the analysis of high-quality genotypes at 525,910 single-nucleotide polymorphisms (SNPs) and 396 copy-number-variable loci in a worldwide sample of 29 populations. Our results produce new inferences about inter-population variation, support the utility of CNVs in human population-genetic research, and serve as a genomic resource for human-genetic studies in diverse worldwide populations.

      1. [Extended Reading] Campbell CD1, Ogburn EL, Lunetta KL, Lyon HN, Freedman ML, Groop LC, Altshuler D, Ardlie KG, Hirschhorn JN. Demonstrating stratification in a European American population. Nat Genet. 2005 Aug;37(8):868-72. Epub 2005 Jul 24. https://www.nature.com/articles/ng1607.

         >Stratification paper before SNPs
 
         >Population stratification occurs in case-control association studies when allele frequencies differ between cases and controls because of ancestry. Stratification may lead to false positive associations, although this issue remains controversial. Empirical studies have found little evidence of stratification in European-derived populations, but potentially significant levels of stratification could not be ruled out. We studied a European American panel discordant for height, a heritable trait that varies widely across Europe, and while genotyping and applying standard analytical methods to 178 SNPs yielded no evidence of stratification, the association between a SNP in the gene LCT and height was found to be largely or completely due to stratification. The failure of standard methods to detect this stratification indicates that new methods may be required.

1. Tomlins SA, Rhodes DR, Perner S, Dhanasekaran SM, Mehra R, Sun XW, Varambally S, Cao X, Tchinda J, Kuefer R, Lee C, Montie JE, Shah RB, Pienta KJ, Rubin MA, Chinnaiyan AM. Science. 2005 Oct 28;310(5748):644-8. Recurrent Fusion of TMPRSS2 and ETS Transcription Factor Genes in Prostate Cancer. https://www.ncbi.nlm.nih.gov/pubmed/16254181.

   >First fusion in cancer being detected by genomics approach.

   >Recurrent chromosomal rearrangements have not been well characterized in common carcinomas. We used a bioinformatics approach to discover candidate oncogenic chromosomal aberrations on the basis of outlier gene expression. Two ETS transcription factors, ERG and ETV1, were identified as outliers in prostate cancer. We identified recurrent gene fusions of the 5' untranslated region of TMPRSS2 to ERG or ETV1 in prostate cancer tissues with outlier expression, and by using fluorescence in situ hybridization, we demonstrated that 23 of 29 prostate cancer samples harbor rearrangements in ERG or ETV1. Cell line experiments suggest that the androgen-responsive promoter elements of TMPRSS2 mediate the overexpression of ETS family members in prostate cancer, and these results have implications in the development of carcinomas and the molecular diagnosis and treatment of prostate cancer.

   1. [Extended Reading] MacDonald JW, Ghosh D. COPA—cancer outlier profile analysis.  Bioinformatics. 2006 Dec 1;22(23):2950-1. Epub 2006 Aug 7. https://www.ncbi.nlm.nih.gov/pubmed/16895932.

      >Chromosomal translocations are common in cancer, and in some cases may be causal in the progression of the disease. Using microarrays, in which the expression of thousands of genes are simultaneously measured, could potentially allow one to detect recurrent translocations for a particular cancer type. Standard statistical tests, such as the t-test are not suited for detecting these translocations, but a simple test based on robust centering and scaling of the data to help detect outlier samples, followed by a search for pairs of samples with mutually exclusive outliers, may be used to find genes involved in recurrent translocations. We have implemented this method, termed Cancer Outlier Profile Analysis (COPA) in an R package (that we call the copa package), and show its applicability on a publicly available dataset.

1. Zhang Y, Liu T, Meyer CA, Eeckhoute J, Johnson DS, Bernstein BE, Nusbaum C, Myers RM, Brown M, Li W, Liu XS. MACS - Model-based Analysis for ChIP-Seq.Genome Biol. 2008;9(9):R137. doi: 10.1186/gb-2008-9-9-r137. Epub 2008 Sep 17. https://genomebiology.biomedcentral.com/articles/10.1186/gb-2008-9-9-r137.

   >Most popular peak caller.

   >We present Model-based Analysis of ChIP-Seq data, MACS, which analyzes data generated by short read sequencers such as Solexa's Genome Analyzer. MACS empirically models the shift size of ChIP-Seq tags, and uses it to improve the spatial resolution of predicted binding sites. MACS also uses a dynamic Poisson distribution to effectively capture local biases in the genome, allowing for more robust predictions. MACS compares favorably to existing ChIP-Seq peak-finding algorithms, and is freely available.

1. Adamson B, Norman TM, Jost M, Cho MY, et al. Cell. 2016 Dec 15;167(7):1867-1882.e21. doi: 10.1016/j.cell.2016.11.048A Multiplexed Single-Cell CRISPR Screening Platform Enables Systematic Dissection of the Unfolded Protein Response. https://www.ncbi.nlm.nih.gov/pubmed/27984733.

   >Purturb-seq. 

   >Functional genomics efforts face tradeoffs between number of perturbations examined and complexity of phenotypes measured. We bridge this gap with Perturb-seq, which combines droplet-based single-cell RNA-seq with a strategy for barcoding CRISPR-mediated perturbations, allowing many perturbations to be profiled in pooled format. We applied Perturb-seq to dissect the mammalian unfolded protein response (UPR) using single and combinatorial CRISPR perturbations, and two genome-scale CRISPR interference (CRISPRi) screens identified genes whose repression perturbs ER homeostasis. Single-cell analyses decoupled the three UPR branches, revealed bifurcated UPR branch activation among cells subject to the same perturbation, and uncovered differential activation of the branches across hits, including an isolated feedback loop between the translocon and IRE1α. These studies provide insight into how the three sensors of ER homeostasis monitor distinct types of stress and highlight the ability of Perturb-seq to dissect complex cellular responses.

   1. [Extended Reading] Dixit A1, Parnas O2, Li B2, Chen J1, Fulco CP3, Jerby-Arnon L2, Marjanovic ND4, Dionne D2, Burks T2, Raychowdhury R2, Adamson B5, Norman TM5, Lander ES6, Weissman JS7, Friedman N8, Regev A9. Perturb-Seq: Dissecting Molecular Circuits with Scalable Single-Cell RNA Profiling of Pooled Genetic Screens.  Cell. 2016 Dec 15;167(7):1853-1866.e17. doi: 10.1016/j.cell.2016.11.038. https://www.ncbi.nlm.nih.gov/pubmed/27984732.

      >Genetic screens help infer gene function in mammalian cells, but it has remained difficult to assay complex phenotypes-such as transcriptional profiles-at scale. Here, we develop Perturb-seq, combining single-cell RNA sequencing (RNA-seq) and clustered regularly interspaced short palindromic repeats (CRISPR)-based perturbations to perform many such assays in a pool. We demonstrate Perturb-seq by analyzing 200,000 cells in immune cells and cell lines, focusing on transcription factors regulating the response of dendritic cells to lipopolysaccharide (LPS). Perturb-seq accurately identifies individual gene targets, gene signatures, and cell states affected by individual perturbations and their genetic interactions. By decomposing many high content measurements into the effects of perturbations, their interactions, and diverse cell metadata, Perturb-seq dramatically increases the scope of pooled genomic assays.

1. Ashburner M., Ball C. A., Blake J. A., Botsteini D., Butler H., et al. , 2000.  Gene ontology: tool for the unification of biology. The Gene Ontology Consortium. Nat. Genet. 25: 25–29. https://www.ncbi.nlm.nih.gov/pubmed/10802651.
   
   >Creation of the Gene Ontology.

   >CANNOT FIND ABSTRACT

   1. [Extended Reading] David Botstein,1 and Gerald R. Fink. Yeast: An Experimental Organism for 21st Century Biology. Genetics. 2011 Nov; 189(3): 695–704. doi:  10.1534/genetics.111.130765. http://www.genetics.org/content/189/3/695.article-info.

      >In this essay, we revisit the status of yeast as a model system for biology. We first summarize important contributions of yeast to eukaryotic biology that we anticipated in 1988 in our first article on the subject. We then describe transformative developments that we did not anticipate, most of which followed the publication of the complete genomic sequence of Saccharomyces cerevisiae in 1996. In the intervening 23 years it appears to us that yeast has graduated from a position as the premier model for eukaryotic cell biology to become the pioneer organism that has facilitated the establishment of the entirely new fields of study called “functional genomics” and “systems biology.” These new fields look beyond the functions of individual genes and proteins, focusing on how these interact and work together to determine the properties of living cells and organisms.

1. Venter JC1, Remington K, Heidelberg JF, Halpern AL, Rusch D, Eisen JA, Wu D, Paulsen I, Nelson KE, Nelson W, Fouts DE, Levy S, Knap AH, Lomas MW,Nealson K, White O, Peterson J, Hoffman J, Parsons R, Baden-Tillson H, Pfannkoch C, Rogers YH, Smith HO. Environmental genome shotgun sequencing of the Sargasso Sea. Science. 2004 Apr 2;304(5667):66-74. Epub 2004 Mar 4. https://www.ncbi.nlm.nih.gov/pubmed/15001713.

   >The idea of using short-gun to find out species diversity. 

   >We have applied "whole-genome shotgun sequencing" to microbial populations collected en masse on tangential flow and impact filters from seawater samples collected from the Sargasso Sea near Bermuda. A total of 1.045 billion base pairs of nonredundant sequence was generated, annotated, and analyzed to elucidate the gene content, diversity, and relative abundance of the organisms within these environmental samples. These data are estimated to derive from at least 1800 genomic species based on sequence relatedness, including 148 previously unknown bacterial phylotypes. We have identified over 1.2 million previously unknown genes represented in these samples, including more than 782 new rhodopsin-like photoreceptors. Variation in species present and stoichiometry suggests substantial oceanic microbial diversity.

   1. [Extended Reading] Turnbaugh PJ1, Hamady M, Yatsunenko T, Cantarel BL, Duncan A, Ley RE, Sogin ML, Jones WJ, Roe BA, Affourtit JP, Egholm M, Henrissat B, Heath AC,Knight R, Gordon JI. Nature. 2009 Jan 22;457(7228):480-4. doi: 10.1038/nature07540. Epub 2008 Nov 30. A core gut microbiome in obese and lean twins. https://www.nature.com/articles/nature07540.

      >The human distal gut harbours a vast ensemble of microbes (the microbiota) that provide important metabolic capabilities, including the ability to extract energy from otherwise indigestible dietary polysaccharides. Studies of a few unrelated, healthy adults have revealed substantial diversity in their gut communities, as measured by sequencing 16S rRNA genes, yet how this diversity relates to function and to the rest of the genes in the collective genomes of the microbiota (the gut microbiome) remains obscure. Studies of lean and obese mice suggest that the gut microbiota affects energy balance by influencing the efficiency of calorie harvest from the diet, and how this harvested energy is used and stored. Analysis of 154 individuals regarding host genotype, environmental exposure, and host adiposity influence yielded 9,920 near full-length and 1,937,461 partial bacterial 16S rRNA sequences, plus 2.14 gigabases from their microbiomes. The results reveal that while the human gut microbiome is shared among family members, each person’s gut microbial community varies in the specific bacterial lineages present, with a comparable degree of co-variation between adult monozygotic and dizygotic twin pairs. However, there was also a wide array of shared microbial genes among sampled individuals, comprising an extensive, identifiable ‘core microbiome’ at the gene, rather than at the organismal lineage, level, demonstrating that a diversity of organismal assemblages can nonetheless yield a core microbiome at a functional level, and that deviations from this core are associated with different physiological states (obese compared with lean).

   1. [Extended Reading] Diversity of the human intestinal microbial flora. Science. 2005 Jun 10;308(5728):1635-8. Ep..ub 2005 Apr 14. Eckburg PB1, Bik EM, Bernstein CN, Purdom E, Dethlefsen L, Sargent M, Gill SR, Nelson KE, Relman DA. https://www.ncbi.nlm.nih.gov/pubmed/15831718.

      >The human endogenous intestinal microflora is an essential "organ" in providing nourishment, regulating epithelial development, and instructing innate immunity; yet, surprisingly, basic features remain poorly described. We examined 13,355 prokaryotic ribosomal RNA gene sequences from multiple colonic mucosal sites and feces of healthy subjects to improve our understanding of gut microbial diversity. A majority of the bacterial sequences corresponded to uncultivated species and novel microorganisms. We discovered significant intersubject variability and differences between stool and mucosa community composition. Characterization of this immensely diverse ecosystem is the first step in elucidating its role in health and disease.

1. The Cancer Genome Atlas Network. Comprehensive molecular portraits of human breast tumours. Nature. 2012 Oct 4;490(7418):61-70. doi: 10.1038/nature11412. Epub 2012 Sep 23. https://www.ncbi.nlm.nih.gov/pubmed/23000897.

   >Included because this is a paper providing a background very relevant to many labs in our department.

   >We analysed primary breast cancers by genomic DNA copy number arrays, DNA methylation, exome sequencing, messenger RNA arrays, microRNA sequencing and reverse-phase protein arrays. Our ability to integrate information across platforms provided key insights into previously defined gene expression subtypes and demonstrated the existence of four main breast cancer classes when combining data from five platforms, each of which shows significant molecular heterogeneity. The biological finding of the four main breast cancer subtypes caused by different subsets of genetic and epigenetic abnormalities raises the hypothesis that much of the clinically observable plasticity and heterogeneity occurs within, and not across, these major biological subtypes of breast cancer.

1. Y. Hao et al., Semi-supervised Learning Predicts Approximately One Third of the Alternative Splicing Isoforms as Functional Proteins. Cell Rep. 12, 183–189 (2015). https://www.ncbi.nlm.nih.gov/pubmed/26146086

   >Predict alternative splicing isoforms

   >Alternative splicing acts on transcripts from almost all human multi-exon genes. Notwithstanding its ubiquity, fundamental ramifications of splicing on protein expression remain unresolved. The number and identity of spliced transcripts that form stably folded proteins remain the sources of considerable debate, due largely to low coverage of experimental methods and the resulting absence of negative data. We circumvent this issue by developing a semi-supervised learning algorithm, positive unlabeled learning for splicing elucidation (PULSE; http://www.kimlab.org/software/pulse), which uses 48 features spanning various categories. We validated its accuracy on sets of bona fide protein isoforms and directly on mass spectrometry (MS) spectra for an overall AU-ROC of 0.85, we predict that around 32% of "exon skipping" alternative splicing events produce stable proteins, suggesting that the process engenders a significant number of previously uncharacterized proteins, and we also provide insights into the distribution of positive isoforms in various functional classes and into the structural effects of alternative splicing.

1. A. Subramanian et al., Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc. Natl. Acad. Sci. U. S. A. 102, 15545–15550 (2005). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1239896/

   >Creation of the Gene Set Enrichment Analysis (GSEA) method

   >Although genomewide RNA expression analysis has become a routine tool in biomedical research, extracting biological insight from such information remains a major challenge. Here, we describe a powerful analytical method called Gene Set Enrichment Analysis (GSEA) for interpreting gene expression data. The method derives its power by focusing on gene sets, that is, groups of genes that share common biological function, chromosomal location, or regulation. We demonstrate how GSEA yields insights into several cancer-related data sets, including leukemia and lung cancer. Notably, where single-gene analysis finds little similarity between two independent studies of patient survival in lung cancer, GSEA reveals many biological pathways in common. The GSEA method is embodied in a freely available software package, together with an initial database of 1,325 biologically defined gene sets.

1. Q. Pan, O. Shai, L. J. Lee, B. J. Frey, B. J. Blencowe, Deep surveying of alternative splicing complexity in the human transcriptome by high-throughput sequencing. Nat. Genet. 40, 1413–1415 (2008). https://www.ncbi.nlm.nih.gov/pubmed/18978789

   >A comprehensive study of alternative splicing complexity in human tissues.

   >We carried out the first analysis of alternative splicing complexity in human tissues using mRNA-Seq data. New splice junctions were detected in approximately 20% of multiexon genes, many of which are tissue specific. By combining mRNA-Seq and EST-cDNA sequence data, we estimate that transcripts from approximately 95% of multiexon genes undergo alternative splicing and that there are approximately 100,000 intermediate- to high-abundance alternative splicing events in major human tissues. From a comparison with quantitative alternative splicing microarray profiling data, we also show that mRNA-Seq data provide reliable measurements for exon inclusion levels.

1. L. Maaten, G. Hinton, Visualizing Data using t-SNE. Journal of Machine Learning Research 9 (2008) 2579-2605 http://www.jmlr.org/papers/v9/vandermaaten08a.html

   >Creation of the t-SNE visualization method

   >We present a new technique called "t-SNE" that visualizes high-dimensional data by giving each datapoint a location in a two or three-dimensional map. The technique is a variation of Stochastic Neighbor Embedding (Hinton and Roweis, 2002) that is much easier to optimize, and produces significantly better visualizations than other non-parametric visualization techniques such as Sammon mapping, Isomap, and Locally Linear Embedding by reducing the tendency to crowd points together in the center of the map. t-SNE is better than existing techniques at creating a single map that reveals structure at many different scales. This is particularly important for high-dimensional data that lie on several different, but related, low-dimensional manifolds, such as images of objects from multiple classes seen from multiple viewpoints. 

1. Y. Katz, E. T. Wang, E. M. Airoldi, C. B. Burge, Analysis and design of RNA sequencing experiments for identifying isoform regulation. Nat. Methods. 7, 1009–1015 (2010). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3037023/

   >A statistical model to estimate expression of alternatively spliced exons and isoforms

   >Through alternative splicing, most human genes express multiple isoforms that often differ in function. To infer isoform regulation from high-throughput sequencing of cDNA fragments (RNA-seq), we developed the mixture-of-isoforms (MISO) model, a statistical model that estimates expression of alternatively spliced exons and isoforms and assesses confidence in these estimates. Incorporation of mRNA fragment length distribution in paired-end RNA-seq greatly improved estimation of alternative-splicing levels. MISO also detects differentially regulated exons or isoforms, and application of MISO implicated the RNA splicing factor hnRNP H1 in the regulation of alternative cleavage and polyadenylation, a role that was supported by UV cross-linking–immunoprecipitation sequencing (CLIP-seq) analysis in human cells. Our results provide a probabilistic framework for RNA-seq analysis, give functional insights into pre-mRNA processing and yield guidelines for the optimal design of RNA-seq experiments for studies of gene and isoform expression.

1. E. E. Schadt, S. Woo, K. Hao, Bayesian method to predict individual SNP genotypes from gene expression data. Nat. Genet. 44, 603–608 (2012) https://www.ncbi.nlm.nih.gov/pubmed/22484626

   >A Bayesian approach to predict SNP genotypes based on RNA expression data

   >RNA profiling can be used to capture the expression patterns of many genes that are associated with expression quantitative trait loci (eQTLs). Employing published putative cis eQTLs, we developed a Bayesian approach to predict SNP genotypes that is based only on RNA expression data. We show that predicted genotypes can accurately and uniquely identify individuals in large populations. When inferring genotypes from an expression data set using eQTLs of the same tissue type (but from an independent cohort), we were able to resolve 99% of the identities of individuals in the cohort at P(adjusted) ≤ 1 × 10(-5). When eQTLs derived from one tissue were used to predict genotypes using expression data from a different tissue, the identities of 90% of the study subjects could be resolved at P(adjusted) ≤ 1 × 10(-5). We discuss the implications of deriving genotypic information from RNA data deposited in the public domain.

1. J. Dutkowski et al., A gene ontology inferred from molecular networks. Nat. Biotechnol. 31, 38–45 (2013). https://www.ncbi.nlm.nih.gov/pubmed/23242164

   >A method to automatically create GO using gene networks

   >Ontologies have proven very useful for capturing knowledge as a hierarchy of terms and their interrelationships. In biology a major challenge has been to construct ontologies of gene function given incomplete biological knowledge and inconsistencies in how this knowledge is manually curated. Here we show that large networks of gene and protein interactions in Saccharomyces cerevisiae can be used to infer an ontology whose coverage and power are equivalent to those of the manually curated Gene Ontology (GO); in fact, the network-extracted ontology (NeXO) contains 4,123 biological terms and 5,766 term-term relations, capturing 58% of known cellular components. We also explore robust NeXO terms and term relations that were initially not cataloged in GO, a number of which have now been added based on our analysis, and using quantitative genetic interaction profiling and chemogenomics, we find further support for many of the uncharacterized terms identified by NeXO, including multisubunit structures related to protein trafficking or mitochondrial function. This work enables a shift from using ontologies to evaluate data to using data to construct and evaluate ontologies.

1. M. Hofree, J. P. Shen, H. Carter, A. Gross, T. Ideker, Network-based stratification of tumor mutations. Nat. Methods. 10, 1108–1115 (2013). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3866081/

   >A network approach for stratification of tumor mutations and subtype clustering

   >Many forms of cancer have multiple subtypes with different causes and clinical outcomes. Somatic tumor genomes provide a rich new source of data for uncovering these subtypes but have proven difficult to compare as two tumors rarely share the same mutations. Here, we introduce a method called Network Based Stratification (NBS) which integrates somatic tumor genomes with gene networks. This approach allows for stratification of cancer into informative subtypes by clustering together patients with mutations in similar network regions. We demonstrate NBS in ovarian, uterine and lung cancer cohorts from The Cancer Genome Atlas, and for each tissue, NBS identifies clear subtypes that are predictive of clinical outcomes such as patient survival, response to therapy or tumor histology. We identify network regions characteristic of each subtype and show how mutation-derived subtypes can be used to train an mRNA expression signature which provides similar information in the absence of DNA sequence.

1. E. R. Gamazon et al., A gene-based association method for mapping traits using reference transcriptome data. Nat. Genet. 47, 1091–1098 (2015). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4552594/

   >A method to associate genetic variation with phenotype

   >Genome-wide association studies (GWAS) have identified thousands of variants robustly associated with complex traits. However, the biological mechanisms underlying these associations are, in general, not well understood. We propose a gene-based association method called PrediXcan that directly tests the molecular mechanisms through which genetic variation affects phenotype. PrediXcan enjoys the benefits of gene-based approaches such as reduced multiple testing burden and a principled approach to the design of follow-up experiments. Our results demonstrate that PrediXcan can detect known and novel genes associated with disease traits and provide insights into the mechanism of these associations.

1. C. Dwork et al., STATISTICS. The reusable holdout: Preserving validity in adaptive data analysis. Science. 349, 636–638 (2015). https://www.ncbi.nlm.nih.gov/pubmed/26250683

   >A method to reuse holdout data sets

   >Misapplication of statistical data analysis is a common cause of spurious discoveries in scientific research. Existing approaches to ensuring the validity of inferences drawn from data assume a fixed procedure to be performed, selected before the data are examined. In common practice, however, data analysis is an intrinsically adaptive process, with new analyses generated on the basis of data exploration, as well as the results of previous analyses on the same data. We demonstrate a new approach for addressing the challenges of adaptivity based on insights from privacy-preserving data analysis. As an application, we show how to safely reuse a holdout data set many times to validate the results of adaptively chosen analyses.

1. H. Y. Xiong et al., RNA splicing. The human splicing code reveals new insights into the genetic determinants of disease. Science. 347, 1254806 (2015). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4362528/

   >A method to associate genetic variation with splicing and disease

   >Advancing whole-genome precision medicine requires understanding how gene expression is altered by genetic variants, especially those that are outside of protein-coding regions. We developed a computational technique that scores how strongly genetic variants alter RNA splicing, a critical step in gene expression whose disruption contributes to many diseases, including cancers and neurological disorders. A genome-wide analysis reveals tens of thousands of variants that alter splicing and are enriched with a wide range of known diseases. Our results provide insight into the genetic basis of spinal muscular atrophy, hereditary nonpolyposis colorectal cancer and autism spectrum disorder.

1. B. Wang, J. Zhu, E. Pierson, D. Ramazzotti, S. Batzoglou, Visualization and analysis of single-cell RNA-seq data by kernel-based similarity learning. Nat. Methods. 14, 414–416 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28263960

   >A method to cluster single-cell RNA-seq data

   >We present single-cell interpretation via multikernel learning (SIMLR), an analytic framework and software which learns a similarity measure from single-cell RNA-seq data in order to perform dimension reduction, clustering and visualization. On seven published data sets, we benchmark SIMLR against state-of-the-art methods. We show that SIMLR is scalable and greatly enhances clustering performance while improving the visualization and interpretability of single-cell sequencing data.

1. T. Nguyen, R. Tagett, D. Diaz, S. Draghici, A novel approach for data integration and disease subtyping. Genome Res. 27, 2025–2039 (2017). https://www.ncbi.nlm.nih.gov/pubmed/29066617

   >A method to integrate multiple genomic data and cluster disease subtypes

   >Advances in high-throughput technologies allow for measurements of many types of omics data, yet the meaningful integration of several different data types remains a significant challenge. Another important and difficult problem is the discovery of molecular disease subtypes characterized by relevant clinical differences, such as survival. Here we present a novel approach, called perturbation clustering for data integration and disease subtyping (PINS), which is able to address both challenges. The framework has been validated on thousands of cancer samples, using gene expression, DNA methylation, noncoding microRNA, and copy number variation data available from the Gene Expression Omnibus, the Broad Institute, The Cancer Genome Atlas (TCGA), and the European Genome-Phenome Archive. The approach is sufficiently general to replace existing unsupervised clustering approaches outside the scope of bio-medical research, with the additional ability to integrate multiple types of data.

1. R. Middleton et al., IRFinder: assessing the impact of intron retention on mammalian gene expression. Genome Biol. 18, 51 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28298237

   >A database of detecting (intron retention) IR from RNA-seq

   >Intron retention (IR) occurs when an intron is transcribed into pre-mRNA and remains in the final mRNA. We have developed a program and database called IRFinder to accurately detect IR from mRNA sequencing data. Analysis of 2573 samples showed that IR occurs in all tissues analyzed, affects over 80% of all coding genes and is associated with cell differentiation and the cell cycle. Frequently retained introns are enriched for specific RNA binding protein sites and are often retained in clusters in the same gene. IR is associated with lower protein levels and intron-retaining transcripts that escape nonsense-mediated decay are not actively translated.

1. T. A. Hopf et al., Mutation effects predicted from sequence co-variation. Nat. Biotechnol. 35, 128–135 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28092658

   >A method to predict mutational effects considering residue dependencies between positions

   >Many high-throughput experimental technologies have been developed to assess the effects of large numbers of mutations (variation) on phenotypes. However, designing functional assays for these methods is challenging, and systematic testing of all combinations is impossible, so robust methods to predict the effects of genetic variation are needed. Most prediction methods exploit evolutionary sequence conservation but do not consider the interdependencies of residues or bases. We present EVmutation, an unsupervised statistical method for predicting the effects of mutations that explicitly captures residue dependencies between positions. We validate EVmutation by comparing its predictions with outcomes of high-throughput mutagenesis experiments and measurements of human disease mutations and show that it outperforms methods that do not account for epistasis. EVmutation can be used to assess the quantitative effects of mutations in genes of any organism, and we provide pre-computed predictions for ∼7,000 human proteins at http://evmutation.org/.

1. V. Y. Kiselev et al., SC3: consensus clustering of single-cell RNA-seq data. Nat. Methods. 14, 483–486 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28346451

   >A method to cluster single cell RNA-seq data

   >Single-cell RNA-seq enables the quantitative characterization of cell types based on global transcriptome profiles. We present single-cell consensus clustering (SC3), a user-friendly tool for unsupervised clustering, which achieves high accuracy and robustness by combining multiple clustering solutions through a consensus approach (http://bioconductor.org/packages/SC3). We demonstrate that SC3 is capable of identifying subclones from the transcriptomes of neoplastic cells collected from patients.

1. L. Haghverdi, A. T. L. Lun, M. D. Morgan, J. C. Marioni, Batch effects in single-cell RNA-sequencing data are corrected by matching mutual nearest neighbors. Nat. Biotechnol. 36, 421–427 (2018). https://www.nature.com/articles/nbt.4091

   >A method for batch correction of single cell RNA-seq data based on the detection of mutual nearest neighbors (MNNs)

   >Altmetric: 224More detail
Analysis | Published: 02 April 2018

Batch effects in single-cell RNA-sequencing data are corrected by matching mutual nearest neighbors
Laleh Haghverdi, Aaron T L Lun, Michael D Morgan & John C Marioni
Nature Biotechnology volume 36, pages 421–427 (2018) | Download Citation

Abstract
Large-scale single-cell RNA sequencing (scRNA-seq) data sets that are produced in different laboratories and at different times contain batch effects that may compromise the integration and interpretation of the data. Existing scRNA-seq analysis methods incorrectly assume that the composition of cell populations is either known or identical across batches. We present a strategy for batch correction based on the detection of mutual nearest neighbors (MNNs) in the high-dimensional expression space. Our approach does not rely on predefined or equal population compositions across batches; instead, it requires only that a subset of the population be shared between batches. We demonstrate the superiority of our approach compared with existing methods by using both simulated and real scRNA-seq data sets, and using multiple droplet-based scRNA-seq data sets, we demonstrate that our MNN batch-effect-correction method can be scaled to large numbers of cells.

1. P. Nowell, The clonal evolution of tumor cell populations. Science. 194, 23–28 (1976). https://www.ncbi.nlm.nih.gov/pubmed/959840

   >The original idea of “tumor progression results from acquired genetic variability within the original clone allowing sequential selection of more aggressive sublines”

   >It is proposed that most neoplasms arise from a single cell of origin, and tumor progression results from acquired genetic variability within the original clone allowing sequential selection of more aggressive sublines. Tumor cell populations are apparently more genetically unstable than normal cells, perhaps from activation of specific gene loci in the neoplasm, continued presence of carcinogen, or even nutritional deficiencies within the tumor. The acquired genetic insta0ility and associated selection process, most readily recognized cytogenetically, results in advanced human malignancies being highly individual karyotypically and biologically. Hence, each patient's cancer may require individual specific therapy, and even this may be thwarted by emergence of a genetically variant subline resistant to the treatment. More research should be directed toward understanding and controlling the evolutionary process in tumors before it reaches the late stage usually seen in clinical cancer.

1. N. Beerenwinkel, R. F. Schwarz, M. Gerstung, F. Markowetz, Cancer evolution: mathematical models and computational inference. Syst. Biol. 64, e1–25 (2015). https://www.ncbi.nlm.nih.gov/pubmed/25293804

   >A review of mathematical models of cancer evolution

   >Cancer is a somatic evolutionary process characterized by the accumulation of mutations, which contribute to tumor growth, clinical progression, immune escape, and drug resistance development. Evolutionary theory can be used to analyze the dynamics of tumor cell populations and to make inference about the evolutionary history of a tumor from molecular data. We review recent approaches to modeling the evolution of cancer, including population dynamics models of tumor initiation and progression, phylogenetic methods to model the evolutionary relationship between tumor subclones, and probabilistic graphical models to describe dependencies among mutations. Evolutionary modeling helps to understand how tumors arise and will also play an increasingly important prognostic role in predicting disease progression and the outcome of medical interventions, such as targeted therapy.

1. M. M. Hoffman et al., Unsupervised pattern discovery in human chromatin structure through genomic segmentation. Nat. Methods. 9, 473–476 (2012). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3340533/

   >A dynamic Bayesian network method for pattern discovery

   >We applied a dynamic Bayesian network method that identifies joint patterns from multiple functional genomics experiments to ChIP-seq histone modification and transcription factor data, and DNaseI-seq and FAIRE-seq open chromatin readouts from the human cell line K562. In an unsupervised fashion, we identified patterns associated with transcription start sites, gene ends, enhancers, CTCF elements, and repressed regions. Software and genome browser tracks are at http://noble.gs.washington.edu/proj/segway/.

1. R. V. Eck, M. O. Dayhoff, Evolution of the structure of ferredoxin based on living relics of primitive amino Acid sequences. Science. 152, 363–366 (1966). https://www.ncbi.nlm.nih.gov/pubmed/17775169

   >Develop the one-letter code used for amino acids by Margaret Dayhoff “the mother and father of bioinformatics”

   >The structure of present-day ferredoxin, with its simple, inorganic active site and its functions basic to photon-energy utilization, suggests the incorporation of its prototype into metabolism very early during biochemical evolution, even before complex proteins and the complete modern genetic code existed. The information in the amino acid sequence of ferredoxin enables us to propose a detailed reconstruction of its evolutionary history. Ferredoxin has evolved by doubling a shorter protein, which may have contained only eight of the simplest amino acids. This shorter ancestor in turn developed from a repeating sequence of the amino acids alanine, aspartic acid or proline, serine, and glycine. We explain the persistence of living relics of this primordial structure by invoking a conservative principle in evolutionary biochemistry: The processes of natural selection severely inhibit any change a well-adapted system on which several other essential components depend.

**## "The Best" in Genomics**
1. **Best TF binding prediction:**
Jens Keilwagen, Stefan Posch, Jan Grau. 2017  Learning from mistakes: Accurate prediction of cell type-specific transcription factor binding. https://www.biorxiv.org/content/early/2017/12/06/230011.

   >Tied first place algorithm for 2017 DREAM ENCODE challenge for predicting transcription factors. 

   1. [Extended Reading] Yuanfang Guan. 2017. GuanLab's Solution to 2017 ENCODE Transcription Factor Binding Site Prediction Challenge (Final Round 1st Place).  https://www.synapse.org/#!Synapse:syn7104742/wiki/407367.

      >To be replaced by manuscript. 

   1. [Extended Reading] Daniel Quang, Xiaohui Xie. 2017 FactorNet: a deep learning framework for predicting cell type specific [cell type-specific] transcription factor binding from nucleotide-resolution sequential data. https://www.biorxiv.org/content/early/2017/06/18/151274.

      >Best-performing deep learning model (overall ranked #3)

1. **Best local assembly:**
Chong Z, Ruan J, Gao M, Zhou W, Chen T, Fan X, Ding L, Lee AY, Boutros P, Chen J, Chen K. 2017.  novoBreak: local assembly for breakpoint detection in cancer genomes. Nature Methods volume14, pages65–67 (2017) doi:10.1038/nmeth.4084. https://www.nature.com/articles/nmeth.4084.

   >Winning solution in 2014 ICGC-TCGA DREAM 8.5 Somatic Mutation Calling Challenge

1. **Best functioning prediction:**
You, Ronghui, et al. "GOLabeler: Improving Sequence-based Large-scale Protein Function Prediction by Learning to Rank." bioRxiv (2017): 145763. https://www.ncbi.nlm.nih.gov/pubmed/29522145.

   >GOLabeler (CAFA3 winner), Rank-learning. 

      1. [Extended Reading] Gong, Qingtian, Wei Ning, and Weidong Tian. "GoFDR: a sequence alignment based method for predicting protein functions." Methods 93 (2016): 3-14. https://www.ncbi.nlm.nih.gov/pubmed/26277418.

         >GoFDR (CAFA2 winner), by identifying ‘functionally discriminative residues’

      1. [Extended Reading] Guan Y, Myers CL, Hess DC, Barutcuoglu Z, Caudy AA, Troyanskaya OG. Predicting gene function in a hierarchical context with an ensemble of classifiers. Genome Biol. 2008;9 Suppl 1:S3. doi: 10.1186/gb-2008-9-s1-s3. Epub 2008 Jun 27. https://www.ncbi.nlm.nih.gov/pubmed/18613947.

         >First place in MouseFunc benchmark (first function prediction benchmark when microarray became available)

1. **Best gene expression prediction:**
Tapio Pahikkala. Antti Airola.  RLScore: Regularized Least-Squares Learners. Journal of Machine Learning Research 17 (2016) 1-5. http://www.jmlr.org/papers/volume17/16-470/16-470.pdf.

   >Best performing in Gene Essentiality Sub 3.

   1. [Extended Reading]  Jianhua Ruan. 2010. A Top-Performing Algorithm for the DREAM3 Gene Expression Prediction Challenge. PLoS One 5(2): e8944. http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0008944. [to be replaced with a newer one]

      >Winning solution for gene level prediction. 

   1. [Extended Reading]  [To add our sub 2 paper.]

      >Check if sub1 was published. 