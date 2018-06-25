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

      1. [Extended Reading] Campbell CD1, Ogburn EL, Lunetta KL, Lyon HN, Freedman ML, Groop LC, Altshuler D, Ardlie KG, Hirschhorn JN. Demonstrating stratification in a European American population. Nat Genet. 2005 Aug;37(8):868-72. Epub 2005 Jul 24. https://www.nature.com/articles/ng1607.

         >Stratification paper before SNPs

1. Tomlins SA, Rhodes DR, Perner S, Dhanasekaran SM, Mehra R, Sun XW, Varambally S, Cao X, Tchinda J, Kuefer R, Lee C, Montie JE, Shah RB, Pienta KJ, Rubin MA, Chinnaiyan AM. Science. 2005 Oct 28;310(5748):644-8. Recurrent Fusion of TMPRSS2 and ETS Transcription Factor Genes in Prostate Cancer. https://www.ncbi.nlm.nih.gov/pubmed/16254181.

   >First fusion in cancer being detected by genomics approach.

   1. [Extended Reading] MacDonald JW, Ghosh D. COPA—cancer outlier profile analysis.  Bioinformatics. 2006 Dec 1;22(23):2950-1. Epub 2006 Aug 7. https://www.ncbi.nlm.nih.gov/pubmed/16895932.

1. Zhang Y, Liu T, Meyer CA, Eeckhoute J, Johnson DS, Bernstein BE, Nusbaum C, Myers RM, Brown M, Li W, Liu XS. MACS - Model-based Analysis for ChIP-Seq.Genome Biol. 2008;9(9):R137. doi: 10.1186/gb-2008-9-9-r137. Epub 2008 Sep 17. https://genomebiology.biomedcentral.com/articles/10.1186/gb-2008-9-9-r137.

   >Most popular peak caller.

1. Adamson B, Norman TM, Jost M, Cho MY, et al. Cell. 2016 Dec 15;167(7):1867-1882.e21. doi: 10.1016/j.cell.2016.11.048A Multiplexed Single-Cell CRISPR Screening Platform Enables Systematic Dissection of the Unfolded Protein Response. https://www.ncbi.nlm.nih.gov/pubmed/27984733.

   >Purturb-seq. 

   1. [Extended Reading] Dixit A1, Parnas O2, Li B2, Chen J1, Fulco CP3, Jerby-Arnon L2, Marjanovic ND4, Dionne D2, Burks T2, Raychowdhury R2, Adamson B5, Norman TM5, Lander ES6, Weissman JS7, Friedman N8, Regev A9. Perturb-Seq: Dissecting Molecular Circuits with Scalable Single-Cell RNA Profiling of Pooled Genetic Screens.  Cell. 2016 Dec 15;167(7):1853-1866.e17. doi: 10.1016/j.cell.2016.11.038. https://www.ncbi.nlm.nih.gov/pubmed/27984732.

1. Ashburner M., Ball C. A., Blake J. A., Botsteini D., Butler H., et al. , 2000.  Gene ontology: tool for the unification of biology. The Gene Ontology Consortium. Nat. Genet. 25: 25–29. https://www.ncbi.nlm.nih.gov/pubmed/10802651.
   
   >Creation of the Gene Ontology.

   1. [Extended Reading] David Botstein,1 and Gerald R. Fink. Yeast: An Experimental Organism for 21st Century Biology. Genetics. 2011 Nov; 189(3): 695–704. doi:  10.1534/genetics.111.130765. http://www.genetics.org/content/189/3/695.article-info.

1. Venter JC1, Remington K, Heidelberg JF, Halpern AL, Rusch D, Eisen JA, Wu D, Paulsen I, Nelson KE, Nelson W, Fouts DE, Levy S, Knap AH, Lomas MW,Nealson K, White O, Peterson J, Hoffman J, Parsons R, Baden-Tillson H, Pfannkoch C, Rogers YH, Smith HO. Environmental genome shotgun sequencing of the Sargasso Sea. Science. 2004 Apr 2;304(5667):66-74. Epub 2004 Mar 4. https://www.ncbi.nlm.nih.gov/pubmed/15001713.

   >The idea of using short-gun to find out species diversity. 

   1. [Extended Reading] Turnbaugh PJ1, Hamady M, Yatsunenko T, Cantarel BL, Duncan A, Ley RE, Sogin ML, Jones WJ, Roe BA, Affourtit JP, Egholm M, Henrissat B, Heath AC,Knight R, Gordon JI. Nature. 2009 Jan 22;457(7228):480-4. doi: 10.1038/nature07540. Epub 2008 Nov 30. A core gut microbiome in obese and lean twins. https://www.nature.com/articles/nature07540.

   1. [Extended Reading] Diversity of the human intestinal microbial flora. Science. 2005 Jun 10;308(5728):1635-8. Ep..ub 2005 Apr 14. Eckburg PB1, Bik EM, Bernstein CN, Purdom E, Dethlefsen L, Sargent M, Gill SR, Nelson KE, Relman DA. https://www.ncbi.nlm.nih.gov/pubmed/15831718.

1. The Cancer Genome Atlas Network. Comprehensive molecular portraits of human breast tumours. Nature. 2012 Oct 4;490(7418):61-70. doi: 10.1038/nature11412. Epub 2012 Sep 23. https://www.ncbi.nlm.nih.gov/pubmed/23000897.

   >Included because this is a paper providing a background very relevant to many labs in our department.

1. Y. Hao et al., Semi-supervised Learning Predicts Approximately One Third of the Alternative Splicing Isoforms as Functional Proteins. Cell Rep. 12, 183–189 (2015). https://www.ncbi.nlm.nih.gov/pubmed/26146086

   >Predict alternative splicing isoforms

1. A. Subramanian et al., Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc. Natl. Acad. Sci. U. S. A. 102, 15545–15550 (2005). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1239896/

   >Creation of the Gene Set Enrichment Analysis (GSEA) method

1. Q. Pan, O. Shai, L. J. Lee, B. J. Frey, B. J. Blencowe, Deep surveying of alternative splicing complexity in the human transcriptome by high-throughput sequencing. Nat. Genet. 40, 1413–1415 (2008). https://www.ncbi.nlm.nih.gov/pubmed/18978789

   >A comprehensive study of alternative splicing complexity in human tissues.

1. L. Maaten, G. Hinton, Visualizing Data using t-SNE. Journal of Machine Learning Research 9 (2008) 2579-2605 http://www.jmlr.org/papers/v9/vandermaaten08a.html

   >Creation of the t-SNE visualization method

1. Y. Katz, E. T. Wang, E. M. Airoldi, C. B. Burge, Analysis and design of RNA sequencing experiments for identifying isoform regulation. Nat. Methods. 7, 1009–1015 (2010). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3037023/

   >A statistical model to estimate expression of alternatively spliced exons and isoforms

1. E. E. Schadt, S. Woo, K. Hao, Bayesian method to predict individual SNP genotypes from gene expression data. Nat. Genet. 44, 603–608 (2012) https://www.ncbi.nlm.nih.gov/pubmed/22484626

   >A Bayesian approach to predict SNP genotypes based on RNA expression data

1. J. Dutkowski et al., A gene ontology inferred from molecular networks. Nat. Biotechnol. 31, 38–45 (2013). https://www.ncbi.nlm.nih.gov/pubmed/23242164

   >A method to automatically create GO using gene networks

1. M. Hofree, J. P. Shen, H. Carter, A. Gross, T. Ideker, Network-based stratification of tumor mutations. Nat. Methods. 10, 1108–1115 (2013). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3866081/

   >A network approach for stratification of tumor mutations and subtype clustering

1. E. R. Gamazon et al., A gene-based association method for mapping traits using reference transcriptome data. Nat. Genet. 47, 1091–1098 (2015). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4552594/

   >A method to associate genetic variation with phenotype

1. C. Dwork et al., STATISTICS. The reusable holdout: Preserving validity in adaptive data analysis. Science. 349, 636–638 (2015). https://www.ncbi.nlm.nih.gov/pubmed/26250683

   >A method to reuse holdout data sets

1. H. Y. Xiong et al., RNA splicing. The human splicing code reveals new insights into the genetic determinants of disease. Science. 347, 1254806 (2015). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4362528/

   >A method to associate genetic variation with splicing and disease

1. B. Wang, J. Zhu, E. Pierson, D. Ramazzotti, S. Batzoglou, Visualization and analysis of single-cell RNA-seq data by kernel-based similarity learning. Nat. Methods. 14, 414–416 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28263960

   >A method to cluster single-cell RNA-seq data

1. T. Nguyen, R. Tagett, D. Diaz, S. Draghici, A novel approach for data integration and disease subtyping. Genome Res. 27, 2025–2039 (2017). https://www.ncbi.nlm.nih.gov/pubmed/29066617

   >A method to integrate multiple genomic data and cluster disease subtypes

1. R. Middleton et al., IRFinder: assessing the impact of intron retention on mammalian gene expression. Genome Biol. 18, 51 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28298237

   >A database of detecting (intron retention) IR from RNA-seq

1. T. A. Hopf et al., Mutation effects predicted from sequence co-variation. Nat. Biotechnol. 35, 128–135 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28092658

   >A method to predict mutational effects considering residue dependencies between positions

1. V. Y. Kiselev et al., SC3: consensus clustering of single-cell RNA-seq data. Nat. Methods. 14, 483–486 (2017). https://www.ncbi.nlm.nih.gov/pubmed/28346451

   >A method to cluster single cell RNA-seq data

1. L. Haghverdi, A. T. L. Lun, M. D. Morgan, J. C. Marioni, Batch effects in single-cell RNA-sequencing data are corrected by matching mutual nearest neighbors. Nat. Biotechnol. 36, 421–427 (2018). https://www.nature.com/articles/nbt.4091

   >A method for batch correction of single cell RNA-seq data based on the detection of mutual nearest neighbors (MNNs)

1. P. Nowell, The clonal evolution of tumor cell populations. Science. 194, 23–28 (1976). https://www.ncbi.nlm.nih.gov/pubmed/959840

   >The original idea of “tumor progression results from acquired genetic variability within the original clone allowing sequential selection of more aggressive sublines”

1. N. Beerenwinkel, R. F. Schwarz, M. Gerstung, F. Markowetz, Cancer evolution: mathematical models and computational inference. Syst. Biol. 64, e1–25 (2015). https://www.ncbi.nlm.nih.gov/pubmed/25293804

   >A review of mathematical models of cancer evolution

1. M. M. Hoffman et al., Unsupervised pattern discovery in human chromatin structure through genomic segmentation. Nat. Methods. 9, 473–476 (2012). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3340533/

   >A dynamic Bayesian network method for pattern discovery

1. R. V. Eck, M. O. Dayhoff, Evolution of the structure of ferredoxin based on living relics of primitive amino Acid sequences. Science. 152, 363–366 (1966). https://www.ncbi.nlm.nih.gov/pubmed/17775169

   >Develop the one-letter code used for amino acids by Margaret Dayhoff “the mother and father of bioinformatics”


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