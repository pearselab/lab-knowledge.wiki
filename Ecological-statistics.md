So you want to calculate ecological diversity indices? Below is a brief introduction!

First, load some useful packages

```{R}
# Phylogenetic diversity
library(pez)
# Ecological diversity in general
library(vegan)
# Functional diversity
library(FD)
```

Now load some example data
```{R}
data(laja)
```

### Alpha diversity of species

Counting the number of species in a site is pretty straightforward as long as your data is in 'vegan' format: species as rows and sites as columns. There is a nice paper on rarefaction, which is one way of 'correcting' for variation in sampling (Colwell, R. K., Chao, A., Gotelli, N. J., Lin, S. Y., Mao, C. X., Chazdon, R. L., & Longino, J. T. (2012). Models and estimators linking individual-based and sample-based rarefaction, extrapolation and comparison of assemblages. Journal of plant ecology, 5(1), 3-21.), but you should also read up on Anne Chao's work (below).

```{R}
# The old-fashioned way
rowSums(river.sites > 0)
# The 'vegan' way
specnumber(river.sites)
```

You can also calculate diversity indices like the Shannon's entropy of sites. This can be converted in 'equivalent species numbers' as well. A good paper on this is: Jost, L., DeVries, P., Walla, T., Greeney, H., Chao, A., & Ricotta, C. (2010). Partitioning diversity for conservation analyses. Diversity and Distributions, 16(1), 65-76.

```{R}
diversity(river.sites, "shannon")
exp(diversity(river.sites, "shannon"))
```

Many diversity indices are related to one-another in what are called "Hill Numbers". You vary a number, called alpha, that alters the relative importance or rare vs. abundant species. It gives you diversity curves, which you can compare to give a more nuanced view than arbitrarily picking a single index to use. It's also more complicated, of course, but that's life I suppose! A good paper for reading about this is Tóthmérész, B. (1995). Comparison of different methods for diversity ordering. Journal of vegetation Science, 6(2), 283-290.


```{R}
renyi(river.sites, hill=TRUE)
plot(renyi(river.sites, hill=TRUE))
```

Anne Chao is kind of a genius, and her lab has come out with a package called `iNEXT` that extends Hill numbers to work with unequally sampled sites, and incorporates phylogenetic and functional diversity. You can read about it all in her amazing review paper: Chao, A., Chiu, C. H., & Jost, L. (2014). Unifying species diversity, phylogenetic diversity, functional diversity, and related similarity and differentiation measures through Hill numbers. Annual Review of Ecology, Evolution, and Systematics, 45, 297-324.

### Beta diversity of species

You can also compare the diversity across sites: how similar site 'a' is to be site 'b', and whether it's more similar to 'b' than 'c'. There are a few definitions of beta-diversity and they're not all quite the same, but this is a good starting point.

The simplest metric, but perhaps not the greatest (it doesn't satisfy the 'triangle inequality'), is Sørensen's index. Any metric like this can be used to form a cluster dendrogram, showing what sites are more similar to one another. Like this:

```{R}
betadiver(river.sites, "sor")
plot(hclust(betadiver(river.sites, "sor")))
```

You should beware nestedness - the tendency for the compositions of some sites to be subsets of the compositions of others - and test for it. A nice review can be found in: Ulrich, W., Almeida‐Neto, M., & Gotelli, N. J. (2009). A consumer's guide to nestedness analysis. Oikos, 118(1), 3-17.. Anyway, measure nestedness using NODF  like this:

```{R}
nestednodf(river.sites)
```

### Randomisation and null models
When testing the structure of ecological datasets, you often need to compare your observation with some expectation under a null randomisation. There's a fantastic introduction to this by Nick Gotelli, and you really should read this paper: Gotelli, N. J. (2000). Null model analysis of species co‐occurrence patterns. Ecology, 81(9), 2606-2621.

### Phylogenetic diversity
If you haven't read my 2014 review of phylogenetic diversity metrics, stop what you're doing and read that now. You can calculate all those metrics using `pez` (see below). I prefer MPD- and MNTD-based metrics (more MNTD because it maps better onto a Brownian motion expectation), and thus all of Matt Helmus' 2007 metrics (Helmus, M. R., Bland, T. J., Williams, C. K., & Ives, A. R. (2007). Phylogenetic measures of biodiversity. The American Naturalist, 169(3), E68-E83.) are fantastic - make sure you read about PSC in the appendix of the paper.

```{R}
# Make a dataset to keep everything in order and square
c.data <- comparative.comm(invert.tree, river.sites)
# Calculate metrics
pez.shape(c.data)
pez.evenness(c.data)
pez.dispersion(c.data)
pez.dissimilarity(c.data)
```

### Function diversity
Functional dispersion (`FDis`) is a measure of the distance between species' in functional trait space and the mean value of species. The community weighted mean (`cwm`) is a measure of the average trait value of species/individuals in a community. You can use changes in dispersion to measure whether species resemble one-another in assemblages: people often say competition --> they don't, and environmental filtering --> they do. CWM will let you know what, exactly, species look like in an assemblage. Again, make sure everything matches up...

```{R}
# Make a nice dataset keeping everything square
c.data <- comparative.comm(invert.tree, river.sites, invert.traits)
# Calculate functional metrics
t <- dbFD(c.data$data, c.data$comm)
```