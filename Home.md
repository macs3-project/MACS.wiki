# Model-based Analysis for ChIP-Seq

## Quick Links:

0. Report of [[MACS2 CPU and Memory Usage]] *need update*
1. How to [[Install MACS2]]
2. How to [[Build Signal Track]] and How to [[Make Simple Coverage Track]]
3. How to [[Call Narrow Peak]] and [[Improve Resolution]]
4. How to [[Call Broader Peak]]
5. How to [[Deal With Pair-end Data]]
6. How to [[Call Differential Binding events]]
7. **Advanced Topic:** How to [[Call peaks using MACS2 subcommands|Advanced: Call peaks using MACS2 subcommands]] so that you can fully customize the analysis

## About

Next generation parallel sequencing technologies made chromatin immunoprecipitation followed by sequencing (ChIP-Seq) a popular strategy to study genome-wide protein-DNA interactions, while creating challenges for analysis algorithms. We present Model-based Analysis of ChIP-Seq (MACS) on short reads sequencers such as Genome Analyzer (Illumina / Solexa). MACS empirically models the length of the sequenced ChIP fragments, which tends to be shorter than sonication or library construction size estimates, and uses it to improve the spatial resolution of predicted binding sites. MACS also uses a dynamic Poisson distribution to effectively capture local biases in the genome sequence, allowing for more sensitive and robust prediction. MACS compares favorably to existing ChIP-Seq peak-finding algorithms, is publicly available open source, and can be used for ChIP-Seq with or without control samples.

Now, the stable version is [version 1.4.3](https://pypi.python.org/pypi/MACS).

And, the stable release of MACS2 is [version 2.0.10](https://pypi.python.org/pypi/MACS2/). You can check out development codes from [Github](https://github.com/taoliu/MACS)

## Author

First version MACS was written by Yong Zhang and [Tao Liu](http://liulab.dfci.harvard.edu/~taoliu/) from Xiaole Shirley Liu's Lab. And Now Tao Liu is the main developer. Ben Schiller helped with differential calling module and pair-end sequencing support. Many users of MACS community contribute their patches.

## Source Code

https://github.com/taoliu/MACS/

## Citation

Our paper has been [published](http://www.ncbi.nlm.nih.gov/sites/entrez?db=pubmed&cmd=search&term=18798982%5Bpmid%5D) in Genome Biology. Please cite "Zhang et al. Model-based Analysis of ChIP-Seq (MACS). *Genome Biol* (2008) vol. 9 (9) pp. R137".

## License

This software is distributed under the terms of BSD License. 

## Contact

If you have any comments, suggestions, questions, bug reports, etc,
feel free to contact: macs dot supporter at gmail. And PLEASE attach
your command line and log messages if possible. 

If you think your question/comment may be interesting to the MACS user
group, please post it to our [google group](http://groups.google.com/group/macs-announcement).