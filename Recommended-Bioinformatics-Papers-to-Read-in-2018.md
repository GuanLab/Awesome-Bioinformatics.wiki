**# Genomics**

**## The "Essentials" in Genomics**
1. Lipman, DJ; Pearson, WR (1985). "Rapid and sensitive protein similarity searches". Science. 227 (4693): 1435–41. doi:10.1126/science.2983426. PMID 2983426
FASTA paper.
   1. [Extended Reading] The BLAST paper: Altschul SF, Gish W, Miller W, Myers EW, Lipman DJ. 1990. Basic local alignment search tool. J Mol Biol. 1990 Oct 5;215(3):403-10.
   1. [to read to decide] Karlin, S. & Altschul, S.F. (1990) "Methods for assessing the statistical significance of molecular sequence features by using general scoring schemes." Proc. Natl. Acad. Sci. USA 87:2264-2268
   1. [Extended Reading] Needleman and Wunsch
1. Bailey TL, Elkan C. 1994. Fitting a mixture model by expectation maximization to discover motifs in biopolymers. Proc Int Conf Intell Syst Mol Biol. 1994;2:28-36. [next to remove from essential]
MEME, the first motif discovery. 
   1. [Extended Reading] P. Dempster, N. M. Laird and D. B. Rubin. 1977. Maximum Likelihood from Incomplete Data via the EM Algorithm. Journal of the Royal Statistical Society. Series B (Methodological) Vol. 39, No. 1 (1977), pp. 1-38
The founding father of the mostly used method --EM-- in biostatistics.

**## The "Popular" in Genomics**
* Trapnell C, Williams B, Pertea G, Mortazavi AGK, van Baren M, Salzberg S, Wold B, Pachter L: Transcript assembly and quantification by RNA-Seq reveals unannotated transcripts and isoform switching during cell differentiation. Nature Biotechnology. 2010, 28: 511-515. 10.1038/nbt.1621.
First -seq alignment.
* Ernst J, Kellis M. ChromHMM: automating chromatin-state discovery and characterization. 2012. Nat Methods. 2012 Feb 28;9(3):215-6. doi: 10.1038/nmeth.1906.
Popular software among biologist for doing clustering on chromosomes.
  * [Extended Reading] HMM
* Alexandrov LB, Nik-Zainal S, Wedge DC, Aparicio SA, Behjati S, Biankin AV, Bignell GR, Bolli N, Borg A, Børresen-Dale AL, Boyault S, Burkhardt B, Butler AP, Caldas C, Davies HR, Desmedt C, Eils R, Eyfjörd JE, Foekens JA, Greaves M, Hosoda F, Hutter B, Ilicic T, Imbeaud S, Imielinski M, Jäger N, Jones DT, Jones D, Knappskog S, Kool M, Lakhani SR, López-Otín C, Martin S, Munshi NC, Nakamura H, Northcott PA, Pajic M, Papaemmanuil E, Paradiso A, Pearson JV, Puente XS, Raine K, Ramakrishna M, Richardson AL, Richter J, Rosenstiel P, Schlesner M, Schumacher TN, Span PN, Teague JW, Totoki Y, Tutt AN, Valdés-Mas R, van Buuren MM, van 't Veer L, Vincent-Salomon A, Waddell N, Yates LR; Australian Pancreatic Cancer Genome Initiative; ICGC Breast Cancer Consortium; ICGC MMML-Seq Consortium; ICGC PedBrain, Zucman-Rossi J, Futreal PA, McDermott U, Lichter P, Meyerson M, Grimmond SM, Siebert R, Campo E, Shibata T, Pfister SM, Campbell PJ, Stratton MR.  Signatures of mutational processes in human cancer. Nature. 2013 Aug 22;500(7463):415-21. doi: 10.1038/nature12477. Epub 2013 Aug 14.
  * The only paper being recommended by >3 independent people so far, so it is in.
  * [Extended Reading] 
* Nik-Zainal S, Van Loo P, Wedge DC, Alexandrov LB, Greenman CD, Lau KW, Raine K, Jones D, Marshall J, Ramakrishna M, Shlien A, Cooke SL, Hinton J, Menzies A, Stebbings LA, Leroy C, Jia M, Rance R, Mudie LJ, Gamble SJ, Stephens PJ, McLaren S, Tarpey PS, Papaemmanuil E, Davies HR, Varela I, McBride DJ, Bignell GR, Leung K, Butler AP, Teague JW, Martin S, Jönsson G, Mariani O, Boyault S, Miron P, Fatima A, Langerød A, Aparicio SA, Tutt A, Sieuwerts AM, Borg Å, Thomas G, Salomon AV, Richardson AL, Børresen-Dale AL, Futreal PA, Stratton MR, Campbell PJ; Breast Cancer Working Group of the International Cancer Genome Consortium. The life history of 21 breast cancers. Cell. 2012 May 25;149(5):994-1007. doi: 10.1016/j.cell.2012.04.023. Epub 2012 May 17.
  * Starting ‘tumor heterogeneity’ by genomics. [all tumor heterogeneity related work goes here]
* Michael S. Lawrence, Petar Stojanov[…] Gad Getz.  Mutational heterogeneity in cancer and the search for new cancer-associated genes. Nature volume499, pages214–218 (11 July 2013) doi:10.1038/nature12213
  * Landmark tumor heterogeneity and cancer gene identification.
  * [Extended Reading] Large-scale identification, mapping, and genotyping of single-nucleotide polymorphisms in the human genome. DG Wang, JB Fan, CJ Siao, A Berno, P Young, R Sapolsky, G Ghandour, ...Science 280 (5366), 1077-1082 
  * [Extended Reading] Discovery and saturation analysis of cancer genes across 21 tumour types. Lawrence MS, Stojanov P, Mermel CH, Robinson JT, Garraway LA, Golub TR, Meyerson M, Gabriel SB,Lander ES, Getz G. Nature. 2014 Jan 23; 505(7484):495-501
  * Tumor mutations saturate as you sequence more.  
* Alipanahi B, Delong A, Weirauch MT, Frey BJ.  2015 Predicting the sequence specificities of DNA- and RNA-binding proteins by deep learning. Nat Biotechnol. 2015 Aug;33(8):831-8. doi: 10.1038/nbt.3300. Epub 2015 Jul 27.
  * First deep learning paper in genomics. 
  * [Extended Reading]: Zhou J, Troyanskaya O.  2015. Predicting effects of noncoding variants with deep learning-based sequence model. Nat Methods. 2015 Oct;12(10):931-4. doi: 10.1038/nmeth.3547. Epub 2015 Aug 24. 
  * Almost same time publication to the listed paper. 




**## The "Best" in Genomics**
* Best TF binding prediction: 
Jens Keilwagen, Stefan Posch, Jan Grau. 2017  Learning from mistakes: Accurate prediction of cell type-specific transcription factor binding   https://www.biorxiv.org/content/early/2017/12/06/230011
Tied first place algorithm for 2017 DREAM ENCODE challenge for predicting transcription factors. 
  * [Extended Reading] Yuanfang Guan. 2017. GuanLab's Solution to 2017 ENCODE Transcription Factor Binding Site Prediction Challenge (Final Round 1st Place).  https://www.synapse.org/#!Synapse:syn7104742/wiki/407367
To be replaced by manuscript. 
  * [Extended Reading] Daniel Quang, Xiaohui Xie. 2017 FactorNet: a deep learning framework for predicting cell type specific [cell type-specific] transcription factor binding from nucleotide-resolution sequential data. https://www.biorxiv.org/content/early/2017/06/18/151274
Best-performing deep learning model (overall ranked #3)
