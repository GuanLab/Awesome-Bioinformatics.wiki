**# B. CLINICAL INFORMATICS**

**## "The Essentials" in Clinical Informatics**
1. Kaplan, E. L.; Meier, P. (1958). "Nonparametric estimation from incomplete observations". J. Amer. Statist. Assn. 53(282): 457–481. doi:10.2307/2281868. JSTOR 2281868. https://web.stanford.edu/~lutian/coursepdf/KMpaper.pdf.

   >K-M curve

   >In lifetesting, medical follow-up, and other fields the observation of the time of occurrence of the event of interest (called a death) may be prevented for some of the items of the sample by the previous occurrence of some other event (called a loss). Losses may be either accidental or controlled, the latter resulting from a decision to terminate certain observations. In either case it is usually assumed in this paper that the lifetime (age at death) is independent of the potential loss time; in practice this assumption deserves careful scrutiny. Despite the resulting incompleteness of the data, it is desired to estimate the proportion P(t) of items in the population whose lifetimes would exceed t (in the absence of such losses), without making any assumption about the form of the function P(t). The observation for each item of a suitable initial event, marking the beginning of its lifetime, is presupposed. 

1. Cox, David R (1972). "Regression Models and Life-Tables". Journal of the Royal Statistical Society, Series B. 34 (2): 187–220. JSTOR 2985181. MR 0341758. http://www.stat.cmu.edu/~ryantibs/journalclub/cox_1972.pdf.

   >The Cox Model

   >The analysis of censored failure times is considered. It is assumed that on each individual are available values of one or more explanatory variables. The hazard function (age-specific failure rate) is taken to be a function of the explanatory variables and unknown regression coefficients multiplied by an arbitrary and unknown function of time. A conditional likelihood is obtained, leading to inferences about the unknown regression coefficients. Some generalizations are outlined.

      1. [Extended Reading] PING WANG, YAN LI, CHANDAN K. REDDY,  Machine Learning for Survival Analysis: A Survey. https://arxiv.org/pdf/1708.04649.pdf

         >Survival analysis is a subfield of statistics where the goal is to analyze and model the data where the outcome
is the time until the occurrence of an event of interest. One of the main challenges in this context is the
presence of instances whose event outcomes become unobservable after a certain time point or when some
instances do not experience any event during the monitoring period; such a phenomenon is called censoring,
which can be effectively handled using survival analysis techniques. Traditionally, statistical approaches
have been widely developed in the literature to overcome this censoring issue, and many machine
learning algorithms are also adapted to effectively handle survival data and tackle other challenging problems
that arise in real-world data. In this survey, we provide a comprehensive and structured review of the
representative statistical methods along with the machine learning techniques used in survival analysis
and provide a detailed taxonomy of the existing methods, and we also discuss several topics that are closely
related to survival analysis and illustrate several successful applications in various real-world application
domains. We hope that this paper will provide a more thorough understanding of the recent advances in
survival analysis and offer some guidelines on applying these approaches to solve new problems that arise
in applications with censored data.

**## "The Popular" in Clinical Informatics**
1. **The popular statistics:**
b. Fisher, 1921. Studies in crop variation. https://digital.library.adelaide.edu.au/dspace/handle/2440/15170. (TO GO AS AN EXTENDED READING)

   >The initiation of the the ANOVA business.

   >In the author's early work at Rothamsted much attention was given to the massive records of weather, crop yields, crop analyses, etc., which had been accumulated during the long history of that research station. The material was obviously of unique value for such problems as that of ascertaining to what extent meteorological readings were capable of supplying a prediction of the crop yields to follow. The present paper was the first of a series devoted to this end, and consists of an examination of the yields of selected plots in Broadbalk wheat field with a view to ascertaining the principal components of their variability as a preliminary to the study of meteorological effects. An important feature of these wheat yields consists in slow changes too consistent to be ascribable to the immediate effects of annual fluctuations in the weather, and differing in kind from the progressive soil deterioration recognisable on plots with insufficient or unbalanced manuring. Evidence is produced converging to the conclusion that varying weed infestation representing a cumulative integration both of seasonal weather and of cultivation practice was a major factor in these slow changes.

   1. Related work: Fisher, Sir Ronald A. (1956) [The Design of Experiments (1935)]. "Mathematics of a Lady Tasting Tea". In James Roy Newman. The World of Mathematics, volume 3. Courier Dover Publications. ISBN 978-0-486-41151-4. [blog.sciencenet.cn/home.php?mod=attachment&id=54113.](blog.sciencenet.cn/home.php?mod=attachment&id=54113.)
      
      >Fisher exact test segment. He did not publish this in a paper.

      >A LADY declares that by tasting a cup of tea made with milk she can discriminate whether the milk or the tea infusion was first added to the cup: We will consider the problem of designing an experiment by means of which this assertion can be tested. For this purpose let us first lay down a simple form of experiment with a view to studying its limitations and its characteristics, both those which appear to be essential to the experimental method, when well developed, and those which are not essential but auxiliary. Out experiment consists in mixing eight cups of tea, four in one way and four in the other, and presenting them to the subject for judgment in a random order. The subject has been told in advance of what the test will consist, namely that she will be asked to taste eight cups, that these shall be four of each kind, and that they shall be presented to her in a random order, that is in an order not determined arbitrarily by human choice, but by the actual manipulation of the physical apparatus used in games of chance, cards, dice, roulettes, etc., or, more expeditiously, from a published collection of random sampling numbers purporting to give the actual results of such manipulation. Her task is to divide the 8 cups into two sets of 4, agreeing, if possible, with the treatments received.

1. Klein RJ, Zeiss C, Chew EY, Tsai JY, Sackler RS, Haynes C, Henning AK, SanGiovanni JP, Mane SM, Mayne ST, Bracken MB, Ferris FL, Ott J, Barnstable C, Hoh J. 2005. Science. 2005 Apr 15;308(5720):385-9. Epub 2005 Mar 10. https://www.ncbi.nlm.nih.gov/pubmed/15761122.

   >First GWAS

   >Age-related macular degeneration (AMD) is a major cause of blindness in the elderly. We report a genome-wide screen of 96 cases and 50 controls for polymorphisms associated with AMD. Among 116,204 single-nucleotide polymorphisms genotyped, an intronic and common variant in the complement factor H gene (CFH) is strongly associated with AMD (nominal P value <10(-7)). In individuals homozygous for the risk allele, the likelihood of AMD is increased by a factor of 7.4 (95% confidence interval 2.9 to 19). Resequencing revealed a polymorphism in linkage disequilibrium with the risk allele representing a tyrosine-histidine change at amino acid 402. This polymorphism is in a region of CFH that binds heparin and C-reactive protein. The CFH gene is located on chromosome 1 in a region repeatedly linked to AMD in family-based studies.

   1. [Extended Reading] Yoav Benjamini and Yosef Hochberg. 1995. Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing. Journal of the Royal Statistical Society. Series B (Methodological) Vol. 57, No. 1 (1995), pp. 289-300. https://www.semanticscholar.org/paper/Controlling-the-False-Discovery-Rate-%3A-A-Practical-Benjamini-Hochberg/9512f52337338232e1ed692748d9f069398ca545.

      >The founding father of the multiple testing business.

      >The common approach to the multiplicity problem calls for controlling the familywise error rate (FWER), but this approach has faults, and we point out a few. A different approach to problems of multiple significance testing is presented. It calls for controlling the expected proportion of falsely rejected hypotheses-the false discovery rate. This error rate is equivalent to the FWER when all hypotheses are true but is smaller otherwise. Therefore, in problems where the control of the false discovery rate rather than that of the FWER is desired, there is potential for a gain in power. A simple sequential Bonferroni-type procedure is proved to control the false discovery rate for independent test statistics, and a simulation study shows that the gain in power is substantial, and the use of the new procedure and the appropriateness of the criterion are illustrated with examples.

   1. [Extended Reading] Wellcome Trust Case Control Consortium. Genome-wide association study of 14,000 cases of seven common diseases and 3,000 shared controls. Nature 447, 661-78 (2007). https://www.nature.com/articles/nature05911.

      >The whole idea of polygenic risk scores is a landmark concept that later got a lot more. 

      >There is increasing evidence that genome-wide association (GWA) studies represent a powerful approach to the identification of genes involved in common human diseases. We describe a joint GWA study (using the Affymetrix GeneChip 500K Mapping Array Set) undertaken in the British population, which has examined ∼2,000 individuals for each of 7 major diseases and a shared set of ∼3,000 controls. Several association signals were identified for these 7 diseases, and association was observed at many previously identified loci. The importance of appropriately large samples was confirmed by the modest effect sizes observed at most loci identified. This study thus represents a thorough validation of the GWA approach. It has also demonstrated that careful use of a shared control group represents a safe and effective approach to GWA analyses of multiple disease phenotypes; has generated a genome-wide genotype database for future studies of common diseases in the British population; and shown that, provided individuals with non-European ancestry are excluded, the extent of population stratification in the British population is generally modest. Our findings offer new avenues for exploring the pathophysiology of these important disorders, and we anticipate that our data, results and software, which will be widely available to other investigators, will provide a powerful resource for human genetics research.

1. John W. Park, M.D., Minetta C. Liu, M.D., Douglas Yee, M.D., Christina Yau, Ph.D., Laura J. van ’t Veer, Ph.D., W. Fraser Symmans, M.D., Melissa Paoloni, D.V.M., Jane Perlmutter, Ph.D., Nola M. Hylton, Ph.D., Michael Hogarth, M.D., Angela DeMichele, M.D., Meredith B. Buxton, Ph.D., et al., for the I-SPY 2 Investigators. Adaptive Randomization of Neratinib in Early Breast Cancer. July 7, 2016 N Engl J Med 2016; 375:11-22. DOI: 10.1056/NEJMoa1513750. https://www.nejm.org/doi/full/10.1056/NEJMoa1513750.

   >The I-SPY trial is the first phase 2 trial to allow candidate drug to reach phase 3 with 80% less patient enrolled, thus potentially saving $1 Billion in drug development cost

   >The heterogeneity of breast cancer makes identifying effective therapies challenging. The I-SPY 2 trial, a multicenter, adaptive phase 2 trial of neoadjuvant therapy for high-risk clinical stage II or III breast cancer, evaluated multiple new agents added to standard chemotherapy to assess the effects on rates of pathological complete response (i.e., absence of residual cancer in the breast or lymph nodes at the time of surgery). We used adaptive randomization to compare standard neoadjuvant chemotherapy plus the tyrosine kinase inhibitor neratinib with control. Neratinib reached the prespecified efficacy threshold with regard to the HER2-positive, hormone-receptor–negative signature. Neratinib added to standard therapy was highly likely to result in higher rates of pathological complete response than standard chemotherapy with trastuzumab among patients with HER2-positive, hormone-receptor–negative breast cancer. 

**## "The Best" in Clinical Informatics**
1. **Best Survival Model:**
Guan, Y. 2015.  Generalizing​ ​right-censored​ ​data​ ​into​ ​standard​ ​regression​ ​problem​ ​through​ ​complete ranking. http://guanlab.ccmb.med.umich.edu/yuanfang/Guan_rank.pdf.

   >Best-performing survival model in 2015 ALS Prize4Life DREAM challenge, the 2017 Multiple Myeloma DREAM challenge.  Generalizing right censored data to standard regression problem.

      1. [Extended Reading]  Huang Z, Zhang H, Boss J, Goutman SA, Mukherjee B, Dinov ID, Guan Y; Pooled Resource Open-Access ALS Clinical Trials Consortium. 2017. Complete hazard ranking to analyze right-censored data: An ALS survival study. PLoS Comput Biol. 2017 Dec 18;13(12):e1005887. doi: 10.1371/journal.pcbi.1005887. eCollection 2017 Dec. https://www.ncbi.nlm.nih.gov/pubmed/29253881.

         >Best-performing survival model in 2015 ALS Prize4Life DREAM challenge

1. **Best model for mixed cohorts:**
Zhu F, Panwar B, Dodge HH, Li H, Hampstead BM, Albin RL, Paulson HL, Guan Y. COMPASS: A computational model to predict changes in MMSE scores 24-months after initial assessment of Alzheimer's disease. Sci Rep. 2016 Oct 5;6:34567. doi: 10.1038/srep34567. https://www.nature.com/articles/srep34567.

   >Winning model’s base learner for Alzheimer’s BigData Challenge, Rheumatoid Arthritis Challenge, ALS Prize4Life DREAM challenge, Multiple Myeloma DREAM challenge, adaptive GPR. 

1. **Best Cox parameter tuning:**
[to update with original research paper published]
