# Automatic Character Alignment

**Version** \
20 August 2026 

**Creator** \
Lucas van der Deijl (University of Groningen)\

**Description**\
This Jupyter Notebook was developed to automatically align parallel characters in different (multilingual) versions of the same play, using TEI-encoded editions from the Drama Corpora Project ([DraCor](https://dracor.org/)). It creates pairs of parallel characters based on the occurrence of their speeches in play A (the source) and play B (the reprint / translation / adaptation), following the assumption that equivalent characters tend to speak at similar moments at similar lenghts in adaptations or translations of plays. Characters are matched using cosine similarity. After all characters are aligned, the script computes a score between 0.0 and 1.0 indicating the similarity between the source and the adaptation. 

**How to use**\
This script should work as a stand-alone Notebook with no additional installation required. By default it loads the data used for the article cited below from GitHub, but the input can be changed in step 3 with any list of parallel editions from the DraCor database.

**More info**\
Lucas van der Deijl (2026). “Modelling Imitatio. Character Alignment and Adaptation Strategies in Early Modern Drama”. In: *Journal of Computational Literary Studies* ? (?). DOI. (forthcoming)
