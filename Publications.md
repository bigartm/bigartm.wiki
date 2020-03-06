The paper most convenient for the first reading is Kochedykov 2017: https://fruct.org/publications/fruct21/files/Koc.pdf

## 2014

* Vorontsov K. V. [Additive Regularization for Topic Models of Text Collections](http://www.machinelearning.ru/wiki/images/2/21/Voron14dan-eng.pdf) // Doklady Mathematics. 2014, Pleiades Publishing, Ltd. — Vol. 89, No. 3, pp. 301–304.

    The first short paper about ARTM (Additive Regularization for Topic Modeling). The regularized EM-algorithm is proposed (without proof). Seven regularizers are described from non-Bayesian point of view: smoothing, sparsing, semi-supervised learning, topic decorrelation, document linking, topic coherence maximization, and document classification.

    Also available: [PDF in Russian](https://s3-eu-west-1.amazonaws.com/artm/voron14dan.pdf).


* Vorontsov K. V., Potapenko A. A. [Tutorial on Probabilistic Topic Modeling: Additive Regularization for Stochastic Matrix Factorization](http://www.machinelearning.ru/wiki/images/1/1f/Voron14aist.pdf) // AIST'2014, Analysis of Images, Social networks and Texts. — Springer International Publishing Switzerland, 2014. Communications in Computer and Information Science (CCIS). Vol. 436. pp. 29–46.

    This tutorial gives an elementary introduction in probabilistic topic modeling based on non-Bayesian approach, called Additive Regularization of Topic Models. ARTM makes topic models easy to design, easy to infer, and easy to explain. ARTM is free of redundant probabilistic assumptions and provides a simple inference for combining and multi-criteria optimization of topic models. 

    Also available: [Poster](http://apotapenko.com/images/Poster_to_RUSSIR.pdf)

## 2015

* Vorontsov K. V., Potapenko A. A. [Additive Regularization of Topic Models](http://www.machinelearning.ru/wiki/images/4/47/Voron14mlj.pdf) // Machine Learning. Special Issue “Data Analysis and Intelligent Optimization with Applications”: Volume 101, Issue 1 (2015), Pp. 303-323.

    The fundamental paper about Additive Regularization of Topic Models (ARTM). The theoretical part of the paper contains a full proof of the regularized EM-algorithm. The survey section provides a pool of regularizers, which can be applied either separately or in combinations. It is shown that many models previously developed within Bayesian framework (including latent Dirichlet allocation, LDA) can be easier inferred and generalized within ARTM. In the experimental part the combination of sparsing, smoothing, and decorrelation is shown to improve several quality measures together with almost no loss of the likelihood.

    Also available: [Poster](http://apotapenko.com/images/Poster_to_Berlin.pdf), [PDF in Russian](https://s3-eu-west-1.amazonaws.com/artm/voron-potap14artm-rus.pdf).


* Vorontsov K. V., Potapenko A. A., Plavin A. V. [Additive Regularization of Topic Models for Topic Selection and Sparse Factorization](http://www.machinelearning.ru/wiki/images/e/e3/Voron15slds.pdf) // The Third International Symposium On Learning And Data Sciences (SLDS 2015). April 20-22, 2015. Royal Holloway, University of London, UK. Springer International Publishing Switzerland 2015, A. Gammerman et al. (Eds.): SLDS 2015, LNAI 9047, pp. 193–202, 2015.

    Determining the optimal number of topics remains a challenging problem in topic modeling. In this paper a simple entropy regularization for topic selection is proposed in terms of ARTM. This regularization gradually eliminates insignificant and linearly dependent topics during EM-iterations. This process converges to the true number of topics on the semi-synthetic data. On real text collections it can be combined with sparsing, smoothing and decorrelation regularizers to produce a sequence of models with different number of well-interpretable topics.

* Vorontsov K. V., Frei O. I., Apishev M. A., Romov P. A., Suvorova M. A. [BigARTM: Open Source Library for Regularized Multimodal Topic Modeling of Large Collections](http://www.machinelearning.ru/wiki/images/e/ea/Voron15aist.pdf) // AIST’2015, Analysis of Images, Social Networks and Texts. Springer International Publishing Switzerland, 2015. Communications in Computer and Information Science (CCIS), pp. 370–384.

    The first announce the BigARTM open source project (http://bigartm.org). The multimodal extension of ARTM is proposed. BigARTM provides the parallel online EM algorithm for learning multimodal ARTMs of large collections. It is shown that BigARTM outperforms other popular packages in quality, runtime and multicriteria functionality.

    Also available: [Slides in English](https://s3-eu-west-1.amazonaws.com/artm/voron15aist-slides.pdf)
    

* Vorontsov K. V., Frei O. I., Apishev M. A., Romov P. A., Suvorova M. A., Yanina A. O. [Non-Bayesian Additive Regularization for Multimodal Topic Modeling of Large Collections](http://www.machinelearning.ru/wiki/images/6/6d/Voron15cikm-tm.pdf) // Proceedings of the 2015 Workshop on Topic Models: Post-Processing and Applications, October 19, 2015, Melbourne, Australia. ACM, New York, NY, USA. pp. 29–37.

    This paper develops the multimodal extension of ARTM theory and BigARTM implementation of online parallelized EM-algorithm for topic modeling. Multimodal ARTM is used for text classification, cross-lingual search and recommending articles of collective blog. In all applications the multiple criteria approach helps to find sparse, diverse, and interpretable topics. 

## 2016

* Frei O., Apishev M. [Parallel Non-blocking Deterministic Algorithm for Online Topic Modeling](http://www.machinelearning.ru/wiki/images/d/d9/Frei16parallel.pdf) // Analysis of Images, Social Networks and Texts. AIST 2016. Communications in Computer and Information Science, vol 661. Springer, pp. 132–144.

    This paper describes an asynchronous parallel algorithm for learning ARTMs with details of architecture and implementation. The algorithm behaves in a fully deterministic fashion, which is typically hard to achieve in a non-blocking parallel implementation. The algorithm is implemented in the BigARTM library (http://bigartm.org). It supports regularizers, modalities, and built-in scores. The BigARTM implementation is much faster compared to Vowpal Wabbit and Gensim packages. The new algorithm brings yet further improvements in CPU utilization, memory usage, and spends even less time to achieve the same perplexity.

* Apishev M., Koltcov S., Koltsova O., Nikolenko S., Vorontsov K. [Additive Regularization for Topic Modeling in Sociological Studies of User-Generated Texts](https://www.researchgate.net/profile/Konstantin_Vorontsov2/publication/318857062_Additive_Regularization_for_Topic_Modeling_in_Sociological_Studies_of_User-Generated_Texts/links/59d69866458515db19c4ff05/Additive-Regularization-for-Topic-Modeling-in-Sociological-Studies-of-User-Generated-Texts.pdf). Advances in Computational Intelligence, 15th Mexican International Conference on Artificial Intelligence, MICAI 2016, Cancún, Quintana Roo, Mexico, October 23–29, 2016. Proceedings, Part I. Lecture Notes in Artificial Intelligence, Volume 10061, pp. 166–181.

    ARTM and BigARTM are used for mining ethnic-related content from Russian-language blogosphere. The seed-words regularization is used in order to find rare highly detailed ethnic-related topics. Human evaluation shows that the ARTM with a specific combination of regularizers is better for this task, finding a larger number of more relevant topics.

* Apishev M., Koltcov S., Koltsova O., Nikolenko S., Vorontsov K. [Mining Ethnic Content Online with Additively Regularized Topic Models](http://www.machinelearning.ru/wiki/images/0/0e/Apishev16mining.pdf). Computación y Sistemas, Vol. 20, No. 3, 2016, pp. 387–403.

    ARTM and BigARTM are used for mining ethnic-related content from Russian-language blogosphere. Additional regularization is proposed for further improvements in mining ethnic-related topics.

* Chirkova N. A., Vorontsov K. V. [Additive Regularization for Hierarchical Multimodal Topic Modeling](http://jmlda.org/papers/doc/2016/no2/Chirkova2016hARTM.pdf) // Journal Machine Learning and Data Analysis. 2(2), pp. 187-200. 2016.

    The first paper about hierarchical ARTM. Topical hierarchy is a multipartite graph constructed by a level-wise downward procedure. Each level of the hierarchy is learned from the text collection, linking topics to the parent level by means of a regularizer. The hierarchy allows child level topic to have several parent topics which is important for multidisciplinary collections of scientific papers. 


## 2017

* Potapenko A. A., Popov A. S., Vorontsov K. V. [Interpretable probabilistic embeddings: bridging the gap between topic models and neural networks](https://arxiv.org/pdf/1711.04154.pdf) // Filchenkov A., Pivovarova L., Žižka J. (eds) Artificial Intelligence and Natural Language. AINL 2017, St. Petersburg, Russia, September 20-23, 2017. — Communications in Computer and Information Science, vol 789. Springer, Cham, 2017. — pp 167-180.

    This paper is inspired by a striking similarity of Word Network Topic Model (WNTM) and recent word embedding techniques (word2vec, paragraph2vec). Both approaches are based on distributional semantics, i.e. they both use word co-occurrence data instead of word-document data. The resulting probabilistic topical embeddings perform on par with Skip-Gram Negative Sampling (SGNS) on word similarity tasks and benefit in the interpretability of the components. The probabilistic document embeddings outperform paragraph2vec on a document similarity task and require less memory and time for training. Furthermore, the multimodal ARTM obtains a high sparsity and learns embeddings for non-textual modalities, such as timestamps and categories.

    Also available: [Poster](http://apotapenko.com/images/PosterToRep4NLP_homepage.pdf), [Slides](http://apotapenko.com/images/slides_ainl.pdf)

* Kochedykov D., Apishev M., Golitsyn L., Vorontsov K. [Fast and Modular Regularized Topic Modelling](https://fruct.org/publications/fruct21/files/Koc.pdf) // Proceeding Of The 21st Conference Of FRUCT (Finnish-Russian University Cooperation in Telecommunications) Association. The seminar on Intelligence, Social Media and Web (ISMW). Helsinki, Finland, November 6-10, 2017. Pp.182–193.

    The review of the most important types of topic models (multimodal, multilingual, temporal, hierarchical, graph-based, and short-text) from the ARTM perspective. The ARTM framework enables to combine any of these types of models in order to create new hybrid models with the desired properties for applications. This leads to a modular “lego-style” technology for topic modelling which is used in the open-source library BigARTM.

* Ianina A., Golitsyn L., Vorontsov K. [Multi-objective topic modeling for exploratory search in tech news](http://www.machinelearning.ru/wiki/images/3/34/Ianina17exploratory.pdf) // Filchenkov A., Pivovarova L., Žižka J. (eds) Artificial Intelligence and Natural Language. AINL 2017, St. Petersburg, Russia, September 20-23, 2017. — Communications in Computer and Information Science, vol 789. Springer, Cham, 2018. — pp 181–193.

    Exploratory search is a paradigm of information retrieval, in which the user’s intention is to learn the subject domain better. The paper considers a typical exploratory search task formulated by a long text query. People usually spend from 10 minutes to an hour to solve such tasks and find dozens of documents using conventional search facilities iteratively. The topic-based document-by-document search is proposed. ARTM regularizers are used to build sparse, diverse and interpretable topics. ARTM modalities are used to incorporate metadata such as n-grams, authors, tags and categories. The coordinate-wise optimization technique is used for balancing regularization coefficients. The evaluation technique is based on crowdsourcing and includes two tasks for assessors: the manual exploratory search and the explicit relevance feedback. Experiments on two popular tech news media show that the regularized topic-based exploratory search outperforms assessors as well as simple baselines, achieving precision and recall of about 90%.


## 2018

* Alekseev V. A., Bulatov V. G., Vorontsov K. V. [Intra-Text Coherence as a Measure of Topic Models Interpretability](http://www.dialog-21.ru/media/4281/alekseevva.pdf) // Computational Linguistics and Intellectual Technologies. Dialogue 2018. Pp. 1-13.

    The coherence is known to be an adequate automatic measure of topic interpretability. It is based on measuring the co-occurrence of the most frequent words for each topic. Nevertheless, experiments show that the words used for this measurement covers only 1-2% of the collection. This may lead to unreliable (both biased and highly variable) estimates. In this paper the new measure called the intra-text coherence is proposed that is defined as an average topical similarity of terms, closely located in the text. 

* Belyy A. V., Seleznova M. S., Sholokhov A. K., Vorontsov K. V. [Quality Evaluation and Improvement for Hierarchical Topic Modeling](http://www.dialog-21.ru/media/4562/belyyavplusetal.pdf) // Computational Linguistics and Intellectual Technologies. Dialogue 2018. Pp. 110-123.

    This paper proposes the automated evaluation metrics for measuring the quality of topic-subtopic relations in a topical hierarchy. The new metric is based on distributional semantics ideas also used for measuring topic coherence. The automated evaluations are compared with human assessments. The proposed metrics can be used to control the quality of ARTM-based hierarchical models.

* Skachkov N. A., Vorontsov K. V. [Improving topic models with segmental structure of texts](http://www.dialog-21.ru/media/4331/skachkovna_vorontsovkv.pdf) // Computational Linguistics and Intellectual Technologies. Dialogue 2018. Pp. 652-661.

    This paper proposes the text segmentation topic model based on E-step regularization in terms of ARTM approach.

## 2019

* Ianina A., Vorontsov K. [Regularized Multimodal Hierarchical Topic Model for Document-by-Document Exploratory Search](https://fruct.org/publications/fruct25/files/Ian.pdf) // Proceeding Of The 25th Conference Of FRUCT (Finnish-Russian University Cooperation in Telecommunications) Association. The seminar on Intelligence, Social Media and Web (ISMW). Helsinki, Finland, November 5-8, 2019. Pp.131–138.

    The hierarchical regularised multimodal topic model is used for document-by-document exploratory search. The topical hierarchy emulates a natural human strategy to focus on subtopics gradually discarding unnecessary information. It is shown that increasing both the number of levels in the hierarchy and the number of topics at each level improves precision and recall of the search.

* Popov A., Bulatov V., Polyudova D., Veselova E. [Unsupervised dialogue intent detection via hierarchical topic model](https://acl-bg.org/proceedings/2019/RANLP 2019/pdf/RANLP108.pdf) // Proceedings of Recent Advances in Natural Language Processing, Varna, Bulgaria, Sep 2–4 2019. Pp. 932–938.

    A hierarchical multimodal ARTM is used to reveal user intents from a collection of unlabeled call center dialogs. The set of user intents is necessary for the domain-oriented chatbot development. The usual way of getting training set for chatbot is to ask the assessors to tag each dialogue statement according to its intent. Unfortunately, performing labeling without any provisional collection structure is difficult since the very notion of the intent is ill-defined. The hierarchical topic model distinguishes between subject-based (e.g. medicine and transport topics) and action-based (e.g. filing of an application and tracking application status) similarities. In order to achieve this, the morphological and syntactic features of words are treated differently on different levels of the hierarchy.

* Eremeev M., Vorontsov K. [Lexical Quantile-Based Text Complexity Measure](https://acl-bg.org/proceedings/2019/RANLP 2019/pdf/RANLP031.pdf) // Proceedings of Recent Advances in Natural Language Processing, Varna, Bulgaria, Sep 2–4 2019. Pp. 270–275.

    A regularized topic model is used for sampling pairs of thematically similar articles from Wikipedia. Then these pairs are used to generate tasks for assessors in a crowdsourcing project for comparative assessment of the cognitive complexity of a text. 

* Egorov E., Nikitin F., Goncharov A., Alekseev V., Vorontsov K. [Topic Modelling for Extracting Behavioral Patterns from Transactions Data](http://www.machinelearning.ru/wiki/images/6/69/Egorov19behavioral.pdf) // Proceedings of International Conference on Artificial Intelligence: Applications and Innovations, Vrdnik Banja, Serbia, 30 September – 4 October 2019, Pp. 40–44.

    Multimodal ARTM is applied to bank transaction data. Cardholders are considered as “documents” in which merchant category codes (MCCs) are written as “words”. Topic model identifies thematic patterns of customer behavior.

## Various Slides

[Additive Regularization of Topic Models](http://apotapenko.com/images/Slides_ETH_final.pdf)

[Additive Regularization of Topic Models and its parallel implementation BigARTM.org](http://apotapenko.com/images/Microsoft_slides.pdf)

[Probabilistic approach for embedding arbitrary features of text](http://apotapenko.com/images/slides_aist.pdf)