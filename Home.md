Welcome to the dft-running-time-prediction wiki!

A DFT-Based Running Time Prediction Algorithm for Web Queries Oscar Rojas, Veronica Gil-Costa and Mauricio Marin.

1 Abstract: Web search engines are built from components capable of processing large
2 amounts of user queries per second in a distributed way. Among them, the index
3 service computes the top-k documents that best match each incoming query by
4 means of a document ranking operation. To achieve high performance, dynamic
5 pruning techniques such as the WAND and BM-WAND algorithms are used to
6 avoid fully processing all of the documents related to a query during the ranking
7 operation. Additionally, the index service distributes the ranking operations among
8 clusters of processors wherein in each processor multi-threading is applied to speed9
up query solution. In this scenario, a query running time prediction algorithm
10 has practical applications in the efficient assignment of processors and threads
11 to incoming queries. We propose a prediction algorithm for the WAND and BM12
WAND algorithms. We experimentally show that our proposal is able to achieve
13 accurate prediction results while significantly reducing execution time and memory
14 consumption as compared against an alternative prediction algorithm. Our proposal
15 applies the discrete Fourier transform(DFT) to represent key features affecting query
16 running time whereas the resulting vectors are used to train a feed-forward neural
17 network with back-propagation.