---
title: 'phylo-knit: interactive visualization of phylogenetic networks in the browser'
tags:
  - phylogenetics
  - phylogenetic networks
  - hybridization
  - visualization
  - Python
  - Julia
authors:
  - name: Nathan Kolbow
    orcid: 0000-0003-0577-0218
    affiliation: 1
  - name: Marianne Bjørner
    affiliation: 1
  - name: Harnoor Singh
    affiliation: 2
  - name: Naman Kanwar
    affiliation: 2
  - name: Fardeen Meeran
    affiliation: 1
  - name: Claudia Solís-Lemus
    orcid: 0000-0002-9789-8915
    affiliation: 1
    corresponding: true
affiliations:
  - name: University of Wisconsin-Madison
    index: 1
  - name: Georgia State University
    index: 2
date: 22 December 2026
bibliography: paper.bib
---

# Summary

The evolutionary history of a group of species is usually represented by a tree,
where speciation events are represented by lineages splitting over time.
Many groups of organisms, however, exchange
genetic material through additional horizontal events such as
hybridization, introgression, or horizontal gene
transfer. These histories are better described by a phylogenetic network, a
graph in which some lineages have two parents. Phylogenetic networks are more
difficult to draw than trees, due to these horizontal events, and the tools that
infer them typically output networks in extended Newick format [@cardona2008extended], a text-based format that
is difficult to inspect or understand directly.

`phylo-knit` is a web application that renders these outputs interactively in
the browser (\autoref{fig:screenshot}). Users can paste or upload a network in
extended Newick format, a set of rooted triplets, or the
output of the hybridization-detection software HyDe [@blischak2018hyde]. Within
the web interface, the network can be rearranged, re-rooted, pruned, restyled, and
exported as a PNG or PDF figure, or as an extended Newick string for further analysis.

# Statement of need

Phylogenetic networks are routinely estimated from genomic data, for example
with SNaQ [@solislemus2016inferring], and hybridizations are
often tested on triplets (sets of three taxa) with HyDe [@blischak2018hyde]. Neither
output is straightforward to inspect directly, and turning such results into
figures usually requires hand-written code in scripting environments such as Julia or R.
Further, no dedicated tool has previously been available to assemble a set of HyDe tests
into a single network.

`phylo-knit` is designed for empirical biologists who want to inspect, adjust,
and export a network without writing code. It provides an interactive view of
any network in extended Newick format along with the most common operations
needed in network analysis, along with options to adjust the layout and style
of its visuals. In addition, it constructs
networks from triplets or HyDe results using LEV1ATHAN [@huber2011practical],
so that the hybridization events supported by HyDe can optionally be viewed
together on top of a user-provided backbone tree.

# State of the field

Several existing tools visualize phylogenetic networks. Dendroscope
[@huson2012dendroscope] is a desktop application for rooted trees and networks
that reads extended Newick and offers multiple layouts and editing operations,
but struggles when networks are unrooted or semi-directed.
IcyTree [@vaughan2017icytree] draws trees and networks from extended Newick
directly in the browser without installation, but provides minimal options for
manually rearranging and restyling its visualizations. Within the PhyloNetworks
[@solislemus2017phylonetworks] ecosystem, networks can be plotted from Julia
with the companion package PhyloPlots, which requires writing code and installation
of further R dependencies. SplitsTree
[@huson2006application] computes and draws split networks, which summarize conflict in the data rather
than representing explicit reticulation events, and therefore address a
different need.

PhyloNet's maximum pseudo-likelihood method [@yu2015maximum] infers networks
from the rooted triplets of a set of gene trees, but it requires gene trees as
input and does not visualize the result. None of these tools builds a network
from a user-supplied set of weighted triplets or from the output of
hybridization tests such as HyDe. LEV1ATHAN [@huber2011practical] constructs
level-1 networks from triplets, but it is a command-line program whose output
must be plotted separately. `phylo-knit` combines network construction from HyDe
results or triplets with interactive visualization in a single interface.
`phylo-knit` connects the established PhyloNetworks, LEV1ATHAN, and d3 [@bostock2011d3]
libraries in a browser interface intended for non-programmers.

# Software design

`phylo-knit` consists of a server written in Python with Flask and a JavaScript
front end. The browser client sends user input to the server as JSON and renders
the network returned in response. The server also hosts the web page
itself, so the application can be run locally or deployed as a website at any
address.

On the server, networks are read, re-rooted, and pruned with PhyloNetworks,
which is called from the Python server through juliacall. Julia [@bezanson2017julia]
and PhyloNetworks are installed automatically on first use. Triplets are
passed to LEV1ATHAN, which builds a level-1 network and returns it in extended
Newick format. Each network is then converted to a graph representation that is
drawn on the client using a d3 force-directed layout. Network modifications made
in the browser, such as re-rooting or hiding leaves, are sent back to the server,
applied with PhyloNetworks, and returned to the client to be redrawn.

HyDe results are converted to triplets before being passed to LEV1ATHAN. For
each test with a $p$-value below a user-selected threshold, the corresponding
hybrid H with parents P1 and P2 contributes the two triplets H P1 | P2 and H P2 | P1,
which together imply a reticulation. A non-significant test contributes the
triplet H P1 | P2, with a corresponding inheritance
probability $\gamma = 0$. Because these default triplets carry limited
information, users can supply a backbone tree whose triplets replace the
defaults. A backbone network is first reduced to its major tree by keeping
the parent edge at each hybrid node with the largest inheritance probability
$\gamma$. Both the current HyDe results table and an older HyDe output format
are accepted.

Because PhyloNetworks and LEV1ATHAN do not run in a browser, `phylo-knit`
requires a backend server rather than operating purely client-side. This
enables network reconstruction and modification in addition to rendering.
LEV1ATHAN restricts networks built from triplets or HyDe results to level-1
networks, in which reticulation cycles do not overlap. Networks
supplied directly in extended Newick have no such restriction. The
force-directed layout lets users arrange large networks manually instead of
imposing a fixed, tree-like layout.

The codebase includes a pytest suite that tests input format conversion,
re-rooting and pruning, error messages for invalid input, and all server routes.
The repository documentation covers installation, local use, server deployment,
and the supported input formats.

# Research impact statement

`phylo-knit` has been used in our research group to assess its performance. It also serves an established user community: HyDe
[@blischak2018hyde] has been cited more than 300 times. HyDe reports its results
as a table of separate tests on three taxa, and `phylo-knit` lets its users view
these results together as a single network without writing code. Examples using HyDe output files are included in the repository, so that users of HyDe can try `phylo-knit` directly.

# AI usage disclosure

`phylo-knit` was designed and originally developed entirely by human authors without the use of generative AI. Generative AI through Claude Opus 5.5 (Anthropic) was recently used to assist in preparing the software for publication by updating the Python-Julia interface and dependencies, writing the test suite and continuous integration workflow, finding and fixing bugs, removing unused code, and writing much of the current documentation. It also wrote a first draft of this paper, which the authors then revised and polished. Claude Opus 5.6 was used to check the revised text and to draft parts of the research impact statement and this disclosure. The authors reviewed, edited, and validated all AI-assisted changes to the code, documentation, and paper, and made all the core design decisions.

# Acknowledgements

This work was supported by the National Science Foundation (DEB-2144367 to CSL). We thank Steven Kelk for permission to distribute LEV1ATHAN with `phylo-knit`.

# Figures

![The `phylo-knit` interface showing a network with ten taxa and two
reticulations, drawn from extended Newick input. Leaves, hybrid nodes and the
root are colored differently; the menus at the top give access to the inputs,
the display settings and the downloads.\label{fig:screenshot}](figure1.png)

# References
