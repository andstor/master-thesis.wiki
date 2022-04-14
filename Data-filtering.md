# Data filtering

## Overview
The contracts downloaded from Etherscan consists of multiple files embedded into one large file. Many of these embedded files are veery popular libraries. In order to balance the dataset, the raw contract file is split into multiple files, expanding the dataset to around 3 times as large. Each file (source code) is then compared to all other files with the same name. If the similarity reaches a certain threshold (90%), one of the two is discarded. The comparison is done with a text distance algorithm named [Jaccard](https://en.wikipedia.org/wiki/Jaccard_index). See next section for a discussion of thee different alternatives.

## Text distance algorithms

Compare different text distance algorithms for code.  
See https://www.joyofdata.de/blog/comparison-of-string-distance-algorithms/