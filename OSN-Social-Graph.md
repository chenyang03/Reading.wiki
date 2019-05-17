# Social Graph Analysis/Sampling

# Basic Graph Properties
* {Leskovec06} J. Leskovec, Christos Faloutsos. Sampling from Large Graphs. In Proc. of ACM SIGKDD, 2006. `comparison among different graph sampling algorithms; scale-down sampling & back-in-time sampling`
* {Newman06} M. E. J. Newman. Modularity and community structure in networks. PNAS, 2006, 103(23):8577-8582. `modularity`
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
* {Leskovec16} Jure Leskovec and Rok Sosič. 2016. SNAP: A General-Purpose Network Analysis and Graph-Mining Library. ACM Trans. Intell. Syst. Technol. 8, 1, Article 1 (July 2016), 20 page.
# Structural Hole
* {Lou13} Tiancheng Lou and Jie Tang. Mining Structural Hole Spanners Through Information Diffusion in Social Networks. Proc. of WWW, 2013. `1% of Twitter users who span structural holes control 25% of the information diffusion on Twitter` [[Code](https://www.aminer.cn/structural-hole)]
* {Gao13} Ge Gao, Pamela Hinds, Chen Zhao. Closure vs. Structural Holes: How Social Network Information and Culture Affect Choice of Collaborators. Proc. of ACM CSCW, 2013. `The Chinese, consistent with the cultural value of Guanxi, more closely followed a closure model, whereas Americans favored neither a closure nor a structural holes model`
* {Rezvani15} Mojtaba Rezvani, Weifa Liang, Wenzheng Xu, Chengfei Liu. Identifying Top-k Structural Hole Spanners in Large-Scale Social Networks. Proc. of ACM CIKM, 2015. `consider the structural hole spanners problem as a set of vertices whose removal will result in the maximum increase on the mean distance of the network`
* {He16} Lifang He, Chun-Ta Lu, Jiaqi Ma, Jianping Cao, Linlin Shen, and Philip S. Yu. Joint Community and Structural Hole Spanner Detectionvia Harmonic Modularity. Proc. of ACM KDD, 2016. `use the harmonic function to model the topological nature of community and SH spanners (high space complexity according to the TKDE'17 paper)` [Code](https://www.cs.uic.edu/~clu/doc/HAM_code.zip)
* {Xu17} Wenzheng Xu, Mojtaba Rezvani, Weifa Liang, Jeffrey Xu Yu, Chengfei Liu. Efficient Algorithms for the Identification of Top-$k$ Structural Hole Spanners in Large Social Networks. IEEE Transactions on Knowledge and Data Engineering, 2017, 29(5):1017-1030.
# Graph Sampling
* {Gjoka10} Minas Gjoka, Maciej Kurant, Carter T Butts, Athina Markopoulou. Walking in Facebook: A Case Study of Unbiased Sampling of OSNs. In Proc. of IEEE Infocom, 2010. `MHRW`
* {Ribeiro10} Bruno Ribeiro and Don Towsley. Estimating and Sampling Graphs with Multidimensional Random Walks. In Proc. of ACM IMC, 2010.
* {Kurant11} Maciej Kurant, Minas Gjoka, Carter T. Butts, Athina Markopoulou. Walking on a Graph with a Magnifying Glass. In Proc. of ACM SIGMETRICS, 2011.