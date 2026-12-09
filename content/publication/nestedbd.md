+++
abstract = "Most statistical phylogenetics analyses use relatively simple continuous-time finite-state Markov models of point substitution to describe molecular evolution, often keeping sequence length fixed, ignoring insertions and deletions (indels) entirely, and making little (if any) allowance for variations in selection pressure due to interactions between amino acids. The simplistic assumptions of these models limit the realism of phylogenetics. We extend the TKF92 model - the canonical hierarchical model combining an outer birth-death process for indels with an inner finite-state Markov chain for substitutions - by introducing additional nesting and latent states, allowing for structural heterogeneity. We compare these TKF92 extensions (which are derived as exact solutions of instantaneous processes, and in which evolutionary time naturally appears as a matrix exponential coefficient) to two classes of neural seq2seq model that are not derived in such a way, but instead take evolutionary time as an input feature: the first class of model being constrained to enforce a TKF92-like structure, and the second lacking any such constraint. We evaluate the per-character perplexities of all models on splits of the PFam database of aligned protein domains. A nested TKF-based model with only 32,000 parameters is highly competitive with neural networks containing tens of millions of parameters, outperforming all but two of the neural architectures tested. Our results indicate that approaches grounded in molecular evolutionary theory may be more parameter-efficient and provide a better fit to real alignments than unconstrained alternatives, supporting the incorporation of CTMC-based model structure within future neural phylogenetic approaches."
title = "Nested birth-death processes are competitive with parameter-heavy neural networks as time-dependent models of protein evolution"
url_pdf = "https://doi.org/10.64898/2026.02.02.702952"
publication = "bioRxiv (preprint)"
date = "2026-03-05"
image = ""
image_preview = ""
math = false
publication_short = ""
selected = false

[[authors]]
    name = "Annabel Large"
    is_member = true
[[authors]]
    name = "Ian Holmes"
    is_member = true
+++


<!-- You can add information in $\LaTeX$ and *Markdown* here. -->
