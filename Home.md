[![light_phylogeny at crates.io](https://img.shields.io/crates/v/light_phylogeny.svg)](https://crates.io/crates/light_phylogeny)
[![light_phylogeny at docs.rs](https://docs.rs/light_phylogeny/badge.svg)](https://docs.rs/light_phylogeny)


# Purpose of the library

Read, build, displays as svg and manipulates phylogenetic trees.

light_phylogeny allows to draw one or several reconciled  gene trees mapped to a species tree (recPhyloXML files), as well as a simple gene trees (phyloXML and newick files). 

Trees must be rooted.





![](https://raw.githubusercontent.com/simonpenel/rectree2svg/6414f14e57131a590558711b9981aca76decbcbe/tree2svg.example.svg)

# Output examples

single gene reconciliation in recphyloxml style :

https://raw.githubusercontent.com/simonpenel/rectree2svg/c75848cc0bbcf32aafb619eafdd1237f980abf8a/FAM000696_reconciliated_recphyloxml.svg

the same gene reconciliation in phyloxml style:

https://raw.githubusercontent.com/simonpenel/rectree2svg/e784162ea8cb4926d77e5748e74fddae036818b2/FAM000696_reconciliated_xml.svg

# Using the API:

https://crates.io/crates/rectree2svg

You may find  code  examples in the "examples" directory.


# Code Examples

You may try the codes in the 'examples' directory:

    cargo run --example read_newick

# Source documentation

See Rust documentation : https://docs.rs/light_phylogeny/

# recPhyloXML documentation

See http://phylariane.univ-lyon1.fr/recphyloxml/

recPhyloXML paper: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6198865/

# phyloXML documentation

See: http://www.phyloxml.org/

phyloXML paper: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2774328/

# Tree drawing algorithms and structures

"Arena" Tree structure  is inspired by the code proposed [here](https://dev.to/deciduously/no-more-tears-no-more-knots-arena-allocated-trees-in-rust-44k6)

Tree drawing algorithms are well explained [here](https://llimllib.github.io/pymag-trees/)  and [here](https://rachel53461.wordpress.com/2014/04/20/algorithm-for-drawing-trees/)

# Licence
[CECILL](https://choosealicense.com/licenses/cecill-2.1/)
