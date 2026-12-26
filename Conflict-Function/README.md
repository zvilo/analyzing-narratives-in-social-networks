# Notebooks for the book on conflict functions

Jupyter notebooks for a new book by Zvi Lotker, a companion to *Analyzing Narratives in Social Networks* (Springer, 2021).

| Notebook | Belongs to | What it does |
|---|---|---|
| [Who spoke after whom](Chapter-01/who_spoke_after_whom.ipynb) | Chapters 1 and 2 | reads the script of *Julius Caesar* and builds the network of its characters |
| [Keeping score](Chapter-03/1_keeping_score.ipynb) | Section 3.2.1 | modularity: greedy, Louvain, leading eigenvector |
| [Cutting the bridges](Chapter-03/2_cutting_the_bridges.ipynb) | Section 3.2.2 | edge betweenness |
| [Following a walker](Chapter-03/3_following_a_walker.ipynb) | Section 3.2.3 | Walktrap and Infomap |
| [Copying the neighbors](Chapter-03/4_copying_the_neighbors.ipynb) | Section 3.2.4 | label propagation |

To run them on your computer:

    pip install -r requirements.txt
    jupyter notebook

Each notebook reads the `.csv` file that lies in its own folder.
