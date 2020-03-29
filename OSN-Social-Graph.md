# Social Graph Analysis/Sampling

# Basic Graph Properties
* {Newman02} M. E. J. Newman, Stephanie Forrest, and Justin Balthrop. Email networks and the spread of computer viruses. Phys. Rev. E, 2002, 66, 035101(R). `if we can protect a suitably selected 10% of the vertices in the net- work, almost all vertices would become immune to an epidemic` [PDF](https://www.cs.unm.edu/~forrest/publications/email-viruses-02.pdf)
* {Leskovec06} J. Leskovec, Christos Faloutsos. Sampling from Large Graphs. In Proc. of ACM SIGKDD, 2006. `comparison among different graph sampling algorithms; scale-down sampling & back-in-time sampling`
* {Mislove07} Alan Mislove, Massimiliano Marcon, Krishna P. Gummadi, Peter Druschel, Bobby Bhattacharjee. Measurement and Analysis of Online Social Networks. Proc. of ACM IMC, 2007.
* {Kwak09} H. Kwak, Y. Choi, Y.H. Eom, and et al. Mining Communities in Networks: a Solution for Consistency and Its Evaluation. In Proc. of ACM IMC, 2009.
* {Wilson09} Christo Wilson, Bryce Boe, Alessandra Sala, Krishna P. N. Puttaswamy and Ben Y. Zhao. User Interactions in Social Networks and their Implications. In Proc. of ACM EuroSys 2009. `interaction graph`
* {Centola10} D. Centola. The Spread of Behavior in an Online Social Network Experiment. Science, 329(5996):1194–1197, 2010. `the effects of network structure on diffusion by studying the spread of health behavior through artificially structured online communities`
* {Jiang10} Jing Jiang, Christo Wilson, Xiao Wang, Peng Huang, Wenpeng Sha, Yafei Dai and Ben Y. Zhao. Understanding Latent Interactions in Online Social Networks. In Proc. of ACM IMC, 2010. `latent graph`
* {Sala10} Alessandra Sala, Lili Cao, Christo Wilson, Robert Zablit, Haitao Zheng and Ben Y. Zhao. Measurement-calibrated Graph Models for Social Network Experiments. In Proc. of WWW, 2010.
* {Ugander12} Johan Ugander, Brian Karrer, Lars Backstrom, Cameron Marlow. The Anatomy of the Facebook Social Graph. arXiv:1111.4503, 2011.
* {Myers14} Seth A. Myers, Aneesh Sharma, Pankaj Gupta, and Jimmy Lin. Information Network or Social Network? The Structure of the Twitter Follow Graph. WWW Workshop, 2014. `a snapshot of the Twitter follow graph from the second half of 2012 with 175 million active users and approximately twenty billion edges`
* {Gabielkov14} Maksym Gabielkov, Ashwin Rao, Arnaud Legout. Studying Social Networks at Scale: Macroscopic Anatomy of the Twitter Social Graph. Proc. of ACM SIGMETRICS, 2014. `macroscopic structure`
* {Leskovec15}  J. Leskovec, E. Horvitz. Geospatial Structure of a Planetary-Scale Social Network. IEEE Transactions on Computational Social Systems (TCSS), 2015. `geographical distances of edges | geographic navigation (navigating through the periphery of the network is relatively easy, but that it is difficult to navigate through the core of the network composed of high-degree nodes)`
* {Zhang15} Jing Zhang, Jie Tang, Cong Ma, Hanghang Tong, Yu Jing, Juanzi Li. Panther: Fast Top-k Similarity Search on Large Networks. Proc. of ACM KDD, 2015. `obtain top-k similar vertices for any vertex in a large network`
* {Leskovec16} Jure Leskovec and Rok Sosič. SNAP: A General-Purpose Network Analysis and Graph-Mining Library. ACM Trans. Intell. Syst. Technol. 8, 1, Article 1 (July 2016), 20 page.
* {Shin18} Kijung Shin, Tina Eliassi-Rad, Christos Faloutsos. Patterns and anomalies in k-cores of real-world graphs with applications. Knowledge and Information Systems, 2018, 54(3):677-710. `k-cores of real-world graphs` [PDF](https://link.springer.com/article/10.1007/s10115-017-1077-6)
# Ego networks
* {Everett05} Martin Everett, Stephen P. Borgatti. Ego network betweenness. Social Networks, 2005, 27(1):31-38. [PDF](http://www.analytictech.com/borgatti/papers/egobet.pdf)
# Community
* {Newman06} M. E. J. Newman. Modularity and community structure in networks. PNAS, 2006, 103(23):8577-8582. `modularity`
* {Yang15} Jaewon Yang and Jure Leskovec. Defining and evaluating network communities based on ground-truth. Knowledge and Information Systems, 2015, 42(1):181-213.
# Graph Embedding
* {Perozzi14} Bryan Perozzi and Rami Al-Rfou and Steven Skiena. DeepWalk: Online Learning of Social Representations. Proc. of KDD, 2014. `develop an algorithm (DeepWalk) that learns social representations of a graph’s vertices, by modeling a stream of short random walks`
* {Tang15} Jian Tang, Meng Qu, Mingzhe Wang, Ming Zhang, Jun Yan, Qiaozhu Mei. LINE: Large-scale Information Network Embedding. Proc. of WWW, 2015.
* {Tang15} Jian Tang, Meng Qu, and Qiaozhu Mei. PTE: Predictive Text Embedding through Large-scale Heterogeneous Text Networks. Proc. of KDD, 2015. 
* {Grover16} Aditya Grover, Jure Leskovec. node2vec: Scalable Feature Learning for Networks. Proc. of KDD, 2016.
* {Hamilton17} William L. Hamilton, Rex Ying, Jure Leskovec. Inductive Representation Learning on Large Graphs. Proc. of NIPS, 2017. `GraphSAGE, a generalinductiveframework that leverages node featureinformation (e.g., text  attributes) to efficiently generate node embeddings forpreviously unseen data`
* {Qiu18} Jiezhong Qiu, Yuxiao Dong, Hao Ma, Jian Li, Kuansan Wang, and Jie Tang. Network Embedding as Matrix Factorization: Unifying DeepWalk, LINE, PTE, and node2vec. Proc. of WSDM, 2018.
* {Qiu19} Jiezhong Qiu, Yuxiao Dong, Hao Ma, Jian Li, Chi Wang, Kuansan Wang, Jie Tang. NetSMF: Large-Scale Network Embedding as Sparse Matrix Factorization. Proc. of WWW, 2019.
* {Kumar19} Srijan Kumar, Xikun Zhang, Jure Leskovec. Predicting Dynamic Embedding Trajectory in Temporal Interaction Networks. Proc. of KDD, 2019. `JODIE, a coupled recurrent neural network model that learns the embedding trajectories of users and items`
# Graph embedding (dynamic)
* {Du18} Lun Du, Yun Wang, Guojie Song, Zhicong Lu, Junshan Wang. Dynamic Network Embedding: An Extended Approach for Skip-gram based Network Embedding. Proc. of IJCAI, 2018. `an extension for the Skip-gram based network embedding methods, which can keep the optimality of the objective in the Skip-gram based methods in theory; not only generalize to the new vertex representation, but also update the most affected original vertex representations during the evolvement of the network`
# Graph Sampling
* {Gjoka10} Minas Gjoka, Maciej Kurant, Carter T Butts, Athina Markopoulou. Walking in Facebook: A Case Study of Unbiased Sampling of OSNs. In Proc. of IEEE Infocom, 2010. `MHRW`
* {Ribeiro10} Bruno Ribeiro and Don Towsley. Estimating and Sampling Graphs with Multidimensional Random Walks. In Proc. of ACM IMC, 2010.
* {Kurant11} Maciej Kurant, Minas Gjoka, Carter T. Butts, Athina Markopoulou. Walking on a Graph with a Magnifying Glass. In Proc. of ACM SIGMETRICS, 2011.