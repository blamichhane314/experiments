# Graph comparison methods

Several large language models were prompted many times, at several sampling temperatures or reasoning efforts, to
state the relations among the items of a fixed list. Each reply is a graph on the listed items, and a model at one
setting, a condition, yields a sample of such graphs. The site compares the conditions with graph kernels and graph
distances, and compares the methods with one another. It uses three datasets. The first contains interaction graphs
of the characters of Game of Thrones, Season 1. The second contains graphs of the relations among the univariate
distributions in the chart of Leemis and McQueston (2008). The third contains graphs of propositions extracted from
news articles, with the model's stance on each proposition and a signed strength on each edge.

The site: https://blamichhane314.github.io/experiments/graph-comparison-methods/

## Contents

| Folder | Contents |
|---|---|
| [data/views](data/views/) | One file per node set. Each file lists the nodes in the order of the prompt, the reference graph where there is one, and the graphs of all conditions, with the edges in the order of the reply. For the propositions, each edge has its signed strength and each node its stance. |
| [data/compare](data/compare/) | One file per node set, and for the propositions one per graph type (simple graphs, or graphs with node and edge features). For each method, a file gives MMD²ᵤ or the energy statistic Eᵤ for every pair of conditions with its permutation p-value. It also gives the coordinates of classical multidimensional scaling and the rank correlations between the methods. |
| [data/got](data/got/) | Files for the Game of Thrones cluster view. They hold the compared graphs with their clusters and the random graphs drawn for comparison, the reference graph with its clusters, and the 25-character graphs. |
| [assets](assets/) | Fonts (Newsreader, Geist and Geist Mono under the SIL Open Font License; Latin Modern under the GUST Font License) and the image at the foot of the page. |
