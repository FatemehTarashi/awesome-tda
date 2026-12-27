# Awesome TDA [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of [Topological Data Analysis (TDA)](https://en.wikipedia.org/wiki/Topological_data_analysis) tools, libraries, papers, and learning resources.

If you know of any other tools or resources, please read the [Contribution Guidelines](https://github.com/FatemehTarashi/awesome-tda/blob/master/CONTRIBUTING.md) and feel free to open a pull request or issue.

<details>
<summary><strong>Quick Start: Which Library Should I Use?</strong></summary>

- **General-purpose Persistent Homology & filtrations (Python / C++):** [GUDHI](#python) or [Ripser.py](#python)
- **GPU-accelerated Vietoris-Rips computations:** [ripser++](#c)
- **Scikit-learn-compatible TDA ML pipelines:** [Giotto-TDA](#python)
- **Time-series & Topological Signal Processing:** [teaspoon](#python)
- **Multiparameter Persistent Homology:** [multipers](#python) or [RIVET](#tools)
- **Topological Deep Learning (graphs, simplicial & cell complexes):** [TopoNetX](#python) and [TopoModelX](#python)
- **High-dimensional data exploration (Mapper):** [KeplerMapper](#python) or [tda-mapper](#python)

</details>

<details>
<summary><strong>Library Comparison Matrix (Python / C++ / PyTorch)</strong></summary>

| Library | Language / Interface | Core Capabilities | GPU / Autodiff | Best For |
| :--- | :--- | :--- | :--- | :--- |
| [GUDHI](https://gudhi.inria.fr/) | C++ / Python | Simplex trees, Rips, Alpha, Cubical, diagram representations | Partial (PyTorch/TF layers) | Full-featured TDA research & geometry |
| [Ripser.py](https://ripser.scikit-tda.org/en/latest/) | C++ / Python | Vietoris-Rips persistent homology | CPU | Fast, lightweight point-cloud homology |
| [ripser++](https://github.com/simonzhang00/ripser-plusplus) | CUDA / C++ / Python | Vietoris-Rips persistent homology | CUDA GPU | Large-scale point clouds with GPU |
| [Giotto-TDA](https://giotto-ai.github.io/gtda-docs/) | Python / C++ | PH, Mapper, vectorization, `scikit-learn` transformers | CPU | End-to-end tabular, image, graph & time-series ML |
| [multipers](https://github.com/DavidLapous/multipers) | Python / C++ | Multiparameter persistent homology | PyTorch Autodiff | Multi-filtration TDA & differentiable pipelines |
| [TopoNetX](https://github.com/pyt-team/TopoNetX) / [TopoModelX](https://github.com/pyt-team/TopoModelX) | Python (PyTorch) | Simplicial, cellular & hypergraph neural networks | PyTorch GPU & Autodiff | Topological Deep Learning |
| [teaspoon](https://github.com/TeaspoonTDA/teaspoon) | Python | Takens' embedding, persistence vectorization | CPU | Time-series & signal processing |
| [tda-mapper](https://github.com/lucasimi/tda-mapper-python) | Python | Scalable `scikit-learn`-compatible Mapper + Plotly/PyVis | CPU | Interactive exploration of high-dim datasets |

</details>

## Contents

<!--lint disable no-missing-blank-lines alphabetize-lists list-item-punctuation-->

- [Theory](#theory)
  - [Algorithms](#algorithms)
  - [Books](#books)
  - [Articles](#articles)
  - [Courses](#courses)
  - [Tutorials and Learning Resources](#tutorials-and-learning-resources)
- [Tools](#tools)
- [Frameworks and Libs](#frameworks-and-libs)
  - [C++](#c)
  - [Go](#go)
  - [Haskell](#haskell)
  - [Java](#java)
  - [Julia](#julia)
  - [Matlab](#matlab)
  - [Python](#python)
  - [R](#r)
  - [Rust](#rust)
  - [Spark](#spark)
- [Useful Links](#useful-links)
  - [Applications (Bioinformatics, Brain Networks & Vision)](#applications-bioinformatics-brain-networks--vision)
  - [Deep Learning & Machine Learning](#deep-learning--machine-learning)
  - [Persistent Homology](#persistent-homology)
  - [Theory and Applications of TDA](#theory-and-applications-of-tda)
  - [Journals and Communities](#journals-and-communities)
  - [Related Awesome Lists](#related-awesome-lists)
- [Events](#events)

<!--lint enable no-missing-blank-lines alphabetize-lists list-item-punctuation-->

## Theory

### Algorithms

- [Chunk](https://www.researchgate.net/publication/235766026_Clear_and_Compress_Computing_Persistent_Homology_in_Chunks) - Fast computation of persistent homology with small memory footprint.
<!-- - [Mapper](http://diglib.eg.org/handle/10.2312/SPBG.SPBG07.091-100) ([brief summary](https://github.com/ognis1205/spark-tda/wiki/Mapper))-->
- [PHrow](https://arxiv.org/pdf/1107.5665.pdf)
- [Twist](https://www.researchgate.net/publication/228605960_Persistent_homology_computation_with_a_twist)
- [Vineyards](https://www.mrzv.org/publications/vineyards)
- [Zigzag persistent homology](https://www.mrzv.org/publications/zigzags/socg09/)
- [Zigzag Persistent Cohomology](https://arxiv.org/pdf/1608.06039.pdf)

### Books

- [A Short Course in Computational Geometry and Topology](https://www.springer.com/gp/book/9783319059563) - Herbert Edelsbrunner.
- [Computational Homology](https://www.amazon.com/dp/1441923543/) - Tomasz Kaczynski, Konstantin Mischaikow, Marian Mrozek.
- :open_book: [Computational Topology: An Introduction](https://www.maths.ed.ac.uk/~v1ranick/papers/edelcomp.pdf) - Herbert Edelsbrunner, John L. Harer.
- :open_book: [Computational Topology for Data Analysis](https://www.cs.purdue.edu/homes/tamaldey/book/CTDAbook/CTDAbook.pdf) - Tamal Krishna Dey, Yusu Wang.
- :open_book: [Elementary Applied Topology](https://www.math.upenn.edu/~ghrist/notes.html) - Robert Ghrist.
- [Fundamentals of Brain Network Analysis](https://www.amazon.com/Fundamentals-Brain-Network-Analysis-Fornito-ebook/dp/B01CRIU886) - Alex Fornito, Andrew Zalesky, Edward T. Bullmore.
- [Geometric and Topological Inference](https://www.researchgate.net/publication/320412992_Geometric_and_Topological_Inference) - Jean-Daniel Boissonnat, Frédéric Chazal, Mariette Yvinec.
- :open_book: [Persistence Theory: From Quiver Representations to Data Analysis](https://geometrica.saclay.inria.fr/team/Steve.Oudot/books/o-pt-fqrtda-15/surv-209.pdf) - Steve Y. Oudot.
- [Topological and Statistical Methods for Complex Data](https://www.springer.com/gp/book/9783662448991) - Janine Bennett, Fabien Vivodtzev, Valerio Pascucci.
- [Topological Based Machine Learning Methods](https://escholarship.org/uc/item/4vr8963d) - Alex Georges.
- [Topological Data Analysis for Genomics and Evolution](https://www.cambridge.org/core/books/topological-data-analysis-for-genomics-and-evolution/FCC8429FAD2B5D1525AEA47A8366D6EB) - Raul Rabadan, Andrew J. Blumberg.
- [Topological Data Analysis for Scientific Visualization](https://www.springer.com/gp/book/9783319715063) - Julien Tierny.
- :open_book: [Topological Deep Learning](https://github.com/pyt-team/tdlbook) - Michael T. Schaub, Yu Zhu, Jean-Baptiste Seby, T. Mitchell Roddenberry, Santiago Segarra.
- :open_book: [Topological Methods for 3D Point Cloud Processing](https://hdl.handle.net/11299/201078) - William Joseph Beksi.
- :open_book: [Topology for Computing](https://api.pageplace.de/preview/DT0400.9780511081309_A23689237/preview-9780511081309_A23689237.pdf) - Afra J. Zomorodian.
- [Topological Methods in Data Analysis and Visualization: Theory, Algorithms, and Applications](https://www.springer.com/gp/book/9783642150135)
- [Topological Methods in Data Analysis and Visualization: Theory, Algorithms, and Applications II](https://www.springer.com/gp/book/9783642231742)
- [Topological Methods in Data Analysis and Visualization: Theory, Algorithms, and Applications III](https://www.springer.com/gp/book/9783319040981)
- [Topological Methods in Data Analysis and Visualization: Theory, Algorithms, and Applications IV](https://www.springer.com/gp/book/9783319446820)
- [Topology-based Methods in Visualization](https://www.springer.com/gp/book/9783540708223) - Helwig Hauser, Hans Hagen, Holger Theisel.

### Articles

- [A Fuzzy Clustering Algorithm for the Mode Seeking Framework](https://arxiv.org/abs/1406.7130) - Bonis, Oudot.
- [A topological data analysis based classification method for multiple measurements](https://arxiv.org/abs/1904.02971) - Riihimäki, Chachólski, Theorell, Hillert, Ramanujam.
- [A User's Guide to Topological Data Analysis](https://learning-analytics.info/journals/index.php/JLA/article/view/5196/6089) - Elizabeth Munch.
- [An introduction to Topological Data Analysis: fundamental and practical aspects for data scientists](https://arxiv.org/abs/1710.04019) - Chazal, Michel.
- [Barcodes: The Persistent Topology of Data](https://www.math.upenn.edu/~ghrist/preprints/barcodes.pdf) - Robert Ghrist.
- [Computing Persistent Homology](https://geometry.stanford.edu/papers/zc-cph-05/zc-cph-05.pdf) - Zomorodian, Carlsson.
- [Deep Learning with Topological Signatures](https://papers.nips.cc/paper/6761-deep-learning-with-topological-signatures.pdf) - Hofer, Kwitt, Niethammer, Uhl.
- [Designing machine learning workflows with an application to topological data analysis](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0225577) - Cawi, La Rosa, Nehorai.
- [Distinguishing cosmologies with topological analysis of 21-cm hydrogen 2D brightness fields at Cosmic Dawn](https://arxiv.org/abs/2611.18407) - Tsizh, Rudakovskyi, Tymchyshyn.
- [Geometry Helps to Compare Persistence Diagrams](https://epubs.siam.org/doi/10.1137/1.9781611974317.9) - Kerber, Morozov, Nigmetov.
- [Homological Algebra and Data](https://www.math.upenn.edu/~ghrist/preprints/HAD.pdf) - Robert Ghrist.
- [Introduction to the R package TDA](https://cran.r-project.org/web/packages/TDA/vignettes/article.pdf) - Fasy, Kim, Lecci, Maria, Millman, Rouvreau.
- [Large Scale computation of Means and Clusters for Persistence Diagrams using Optimal Transport](https://arxiv.org/abs/1805.08331) - Lacombe, Cuturi, Oudot.
- [Sampling real algebraic varieties for topological data analysis](https://arxiv.org/abs/1802.07716) - Dufresne, Edwards, Harrington, Hauenstein.
- [Stratifying Multiparameter Persistent Homology](https://arxiv.org/pdf/1708.07390.pdf) - Harrington, Otter, Schenck, Tillmann.
- [Text Mining using Topological Data Analysis. An introduction](https://www.researchgate.net/publication/323705256_Text_Mining_using_Topological_Data_Analysis_An_introduction) - Carrazana, Chong.
- [Topological Data Analysis](https://arxiv.org/abs/1609.08227) - Larry Wasserman.
- [Topological Data Analysis and Its Application to Time-Series Data Analysis](https://www.fujitsu.com/global/documents/about/resources/publications/fstj/archives/vol55-2/paper15.pdf) - Umeda, Kaneko, Kikuchi.
- [Topological Data Analysis and Machine Learning Theory](https://www.birs.ca/workshops/2012/12w5081/report12w5081.pdf) - Carlsson, Jardine, Feichtner-Kozlov, Morozov.
- [Topological Data Analysis for Object Data](https://arxiv.org/abs/1804.10255) - Patrangenaru, Bubenik, Paige, Osborne.
- [Topology and Data](https://www.ams.org/journals/bull/2009-46-02/S0273-0979-09-01249-X/S0273-0979-09-01249-X.pdf) - Gunnar Carlsson.
- [Two-Tier Mapper: a user-independent clustering method for global gene expression analysis based on topology](https://arxiv.org/abs/1801.01841) - Jeitziner, Carrière, Rougemont, Oudot, Hess, Brisken.
- [Why Topology for Machine Learning and Knowledge Extraction?](https://res.mdpi.com/d_attachment/make/make-01-00006/article_deploy/make-01-00006.pdf) - Massimo Ferri.

### Courses

- [Computational Topology and Data Analysis](http://web.cse.ohio-state.edu/~dey.8/course/CTDA/CTDA.html) - Course is not active, but the course notes are useful.
- [Topological Data Analysis](http://www.enseignement.polytechnique.fr/informatique/INF556/#Synopsis) - Course is not active, but the course notes are useful.
- [Topics in topology: Scientific and engineering applications of algebraic topology](http://homepage.math.uiowa.edu/~idarcy/AT/prelectures.html) - 2013 lecture series.

### Tutorials and Learning Resources

- [A Mathematician's Perspective on Topological Data Analysis and R](https://rviews.rstudio.com/2018/11/14/a-mathematician-s-perspective-on-topological-data-analysis-and-r/) - Introductory guide to TDA workflows in R.
- [AATRN YouTube Channel](https://www.youtube.com/@aatrn1) - Recorded talks and seminars on applied algebraic topology and TDA.
- [Applied Algebraic Topology Research Network](https://appliedtopology.org/) - Events, seminars, workshops, and community resources for applied topology.
- [GUDHI Tutorials](https://gudhi.inria.fr/tutorials/) - Official tutorials for the GUDHI library.
- [Scikit-TDA Tutorial](https://docs.scikit-tda.org/en/latest/notebooks/scikit-tda%20Tutorial.html) - Introductory tutorial for the Scikit-TDA ecosystem.
- [Topological Data Analysis - A Python Tutorial](https://www.thekerneltrip.com/statistics/topological-data-analysis-tutorial/) - Introductory Python tutorial.
- [Topological Machine Learning Lectures](https://www.youtube.com/@Pseudomanifold) - Video lecture series on topological machine learning by Bastian Rieck.

## Tools

- [DONUT](https://donut.topology.rocks/) - Database of Original & Non-Theoretical Uses of Topology; a curated literature database of real-world applied topology.
- [Hera](https://github.com/anigmetov/hera) - Software for bottleneck and Wasserstein distances between persistence diagrams.
- [HomCloud](https://homcloud.dev/index.en.html) - Persistent homology software with a Python interface, used especially for scientific and materials-data analysis.
- [RIVET](https://github.com/rivetTDA/rivet) - Visualization and analysis of two-parameter persistent homology with a [Python API](https://github.com/rivetTDA/rivet-python/).
- [TdaToolbox](https://github.com/merylldindin/topologyx) - Tools that may be applied to data science in general.

## Frameworks and Libs

### C++

- [Aleph](https://github.com/Pseudomanifold/Aleph) - Versatile C++ library for persistent homology, intersection homology, and diverse scientific data formats.
- [Ctl](https://github.com/appliedtopology/ctl) - C++11 library for building neighborhood graphs and cellular complexes, computing persistent homology over finite fields, and running parallel algorithms for homology. Can be used with C++, Python, MATLAB, and R.
- [Cubical Ripser](https://github.com/shizuo-kaji/CubicalRipser) - Software for computing persistent homology of cubical complexes, especially useful for image and volume data.
- [Dionysus](http://mrzv.org/software/dionysus/) - Computing persistent (co)homology, including persistent cohomology, vineyards, and zigzag persistent homology algorithms.
- [DIPHA](https://github.com/DIPHA/dipha) - Distributed persistent homology computation with MPI support.
- [Flagser](https://github.com/luetge/flagser) - Computes homology of directed flag complexes.
- [PHAT](https://github.com/blazs/phat) - Persistent Homology Algorithm Toolbox.
- [ripser++](https://github.com/simonzhang00/ripser-plusplus) - GPU-accelerated computation of Vietoris-Rips persistent homology using CUDA (with Python bindings).
- [Topology ToolKit (TTK)](https://topology-tool-kit.github.io/) - Efficient and generic topological data analysis and visualization.

### Go

- [TDA](https://github.com/kshedden/tda) - Some methods are provided for gridded data, such as images.

### Haskell

- [Persistence](https://hackage.haskell.org/package/Persistence) - Persistent homology computations in Haskell.

### Java

- [JavaPlex](https://github.com/appliedtopology/javaplex) - The JavaPlex library implements persistent homology and related techniques. It is designed for ease of use from MATLAB and Java-based systems.

### Julia

- [Eirene.jl](https://github.com/Eetion/Eirene.jl) - For homological persistence.
- [GeometricDatasets.jl](https://github.com/JuliaTDA/GeometricDatasets.jl) - Generate canonical geometric benchmark datasets for TDA in Julia.
- [JuliaTDA](https://github.com/JuliaTDA) - Organization collecting Julia packages for topological data analysis.
- [PersistenceDiagrams.jl](https://github.com/mtsch/PersistenceDiagrams.jl) - Types and utilities for working with persistence diagrams in Julia.
- [Ripserer.jl](https://github.com/mtsch/Ripserer.jl) - Flexible and efficient pure-Julia implementation of the Ripser algorithm for computing persistent homology.
- [TDA.jl](https://github.com/wildart/TDA.jl) - Provides persistence diagrams and barcodes, nerve, and Mapper tools for topological data analysis.
- [TDAmapper.jl](https://github.com/JuliaTDA/ToMATo.jl) - Mapper algorithm tools for Julia.
- [ToMATo.jl](https://github.com/JuliaTDA/ToMATo.jl) - ToMATo clustering in Julia.

### Matlab

- [Clique Top](https://github.com/nebneuron/clique-top) - Topological analysis of symmetric matrices.

### Python

- [BATS.py](https://github.com/CompTop/BATS.py) - Python bindings for Basic Applied Topology Subprograms supporting zigzag homology and cell complexes.
- [cechmate](https://github.com/scikit-tda/cechmate) - Custom simplicial filtration constructors for Čech, Alpha, and Vietoris-Rips complexes in the Scikit-TDA ecosystem.
- [Dionysus 2](https://mrzv.org/software/dionysus2/) - Library for computing persistent homology in C++ with Python bindings.
- [GDA Public](https://geomdata.github.io/gda-public/) - Several fundamental tools by Geometric Data Analytics Inc. ([geomdata](http://www.geomdata.com)).
- [giotto-ph](https://pypi.org/project/giotto-ph/) - High-performance persistent homology backend for Vietoris-Rips filtrations.
- [Giotto-TDA](https://giotto-ai.github.io/gtda-docs/) - A `scikit-learn`-compatible library for end-to-end topological machine learning, including Mapper, persistent homology, vectorization methods for persistence diagrams, and preprocessing components for time series, graphs, images, and point clouds ([paper](https://openreview.net/forum?id=fjQtZJOCTXf)).
- [GUDHI](https://gudhi.inria.fr/) - Geometry Understanding in Higher Dimensions, with a Python interface.
- [HomologyLab](https://github.com/amlakbekaluachule/homologylab) - Persistent homology engine from scratch in NumPy: Betti numbers, Vietoris-Rips filtrations, persistence diagrams, exact bottleneck and Wasserstein distances, with tests and an interactive browser demo.
- [KeplerMapper](https://github.com/scikit-tda/kepler-mapper) - TDA Mapper algorithm for visualization of high-dimensional data. It can use Scikit-Learn API-compatible clustering and scaling algorithms.
- [Knotter](https://github.com/rosinality/knotter) - Implementation of the Mapper algorithm for TDA.
- [Mapper Implementation](https://github.com/ksanjeevan/mapper-tda) - Topological data analysis for high-dimensional dataset exploration.
- [MoguTDA](https://github.com/stephenhky/MoguTDA) - Numerical calculation of algebraic topology for TDA, including simplicial complexes and estimates of homology and Betti numbers.
- [multipers](https://github.com/DavidLapous/multipers) - Scikit-learn-compatible Python library for multiparameter persistent homology with PyTorch autodiff support.
- [OpenTDA](https://github.com/outlace/OpenTDA) - Python library for topological data analysis.
- [Persim](https://persim.scikit-tda.org/en/latest/) - Tools for analyzing persistence diagrams.
- [pyflagser](https://github.com/giotto-ai/pyflagser) - Python API for Flagser, computing homology of directed flag complexes.
- [Python Mapper](http://danifold.net/mapper/introduction.html) - Mapper algorithm implementation with a graphical user interface.
- [Qsv](https://github.com/RottenFruits/qsv) - Data structure visualizer.
- [quaternion-monoid-algebra](https://github.com/consigcody94/quaternion-monoid-algebra) - Compositional monoid algebra over quaternion state packets, with machine-checked proofs that composing a configuration with a common element preserves persistence diagrams exactly; validated on TUM RGB-D and EuRoC MAV pose streams.
- [Ripser.py](https://ripser.scikit-tda.org/en/latest/) - Lean persistent homology package.
- [Scikit-TDA](https://scikit-tda.org/) - Python ecosystem for topological data analysis.
- [ScTDA](https://github.com/CamaraLab/scTDA) - Tools for preprocessing, analysis, and exploration of single-cell RNA-seq data based on topological representations.
- [tda-mapper](https://github.com/lucasimi/tda-mapper-python) - Scalable scikit-learn-compatible implementation of the Mapper algorithm with Plotly/PyVis visualizations and an interactive web app.
- [teaspoon](https://github.com/TeaspoonTDA/teaspoon) - Comprehensive Python library for Topological Signal Processing (TSP), time-series analysis via Takens' embedding, and persistence vectorization.
- [TMAP](https://tmap.readthedocs.org) - Population-scale microbiome data analysis.
- [TopoBenchmarkX](https://github.com/geometric-intelligence/topobench) - A modular benchmarking library for topological deep learning on graphs and higher-order topological domains.
- [TopoDrift](https://github.com/FranzuBaren/topodrift) - Open benchmark for topological drift detection: evaluates persistent homology against KS/MMD/PSI on 7 regime types invisible to classical statistics.
- [TopoModelX](https://github.com/pyt-team/TopoModelX) - A Python library for topological deep learning using PyTorch, supporting simplicial, cellular, and hypergraph neural networks.
- [TopoNetX](https://github.com/pyt-team/TopoNetX) - A Python library for computing and machine learning on topological domains (simplicial complexes, cell complexes, and combinatorial complexes).
- [torch_topological](https://pytorch-topological.readthedocs.io/) - Topological machine learning tools for PyTorch.
- [torch-tda](https://github.com/CompTop/torch-tda) - Automatic differentiation utilities for topological data analysis.
- [torchph](https://c-hofer.github.io/torchph/) - PyTorch extensions for persistent homology and differentiable persistent homology computations.
- [TopologyLayer](https://github.com/bruel-gabrielsson/TopologyLayer) - PyTorch-compatible persistent homology layers and featurization tools.
- [wafer-map-tda](https://github.com/janhavi-giri/wafer-map-tda) - Python pipeline and educational notebooks for extracting Vietoris–Rips persistence features and Mapper graphs to classify semiconductor wafer map defect patterns.

### R

- [ggtda](https://github.com/tdaverse/ggtda) - `ggplot2` layers for visualizing constructions and statistics from topological data analysis.
- [phutil](https://tdaverse.github.io/phutil/) - Utilities and common data structures for persistence data analysis in R.
- [ripserr](https://github.com/tdaverse/ripserr) - R interface to Ripser and Cubical Ripser for persistent homology of point-cloud, image, and volume data.
- [TDA](https://cran.r-project.org/web/packages/TDA/) - Tools for statistical analysis of persistent homology and density clustering.
- [TDAmapper](https://github.com/paultpearson/TDAmapper/) - R package for using discrete Morse theory to analyze a dataset with the Mapper algorithm described in Singh, Mémoli, and Carlsson (2007).
- [TDAstats](https://github.com/tdaverse/TDAstats) - Computing persistent homology.
- [TDAvec](https://cran.r-project.org/web/packages/TDAvec/) - Vector summaries of persistence diagrams for use in statistical and machine-learning workflows.
- [tdaverse](https://github.com/tdaverse/tdaverse) - Collection of R packages for topological data analysis.

### Rust

- [cocycle-rs](https://github.com/Aequiludium/cocycle-rs) - Topological data analysis in pure Rust: Vietoris–Rips persistence and persistence-diagram descriptors.

### Spark

- [Spark Mapper](https://github.com/log0ymxm/spark-mapper) - Estimating a lower-dimensional simplicial complex from a dataset.
- [Spark TDA](https://github.com/ognis1205/spark-tda) - Scalable topological data analysis package.

## Useful Links

### Applications (Bioinformatics, Brain Networks & Vision)

- [An algebraic topological method for multimodal brain networks comparisons](https://www.frontiersin.org/articles/10.3389/fpsyg.2015.00904/full)
- [Complex Brain Network Analysis and Its Applications to Brain Disorders: A Survey](https://new.hindawi.com/journals/complexity/2017/8362741/)
- [Functional Brain Network Topology Discriminates between Patients with Minimally Conscious State and Unresponsive Wakefulness Syndrome](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6463121/)
- [List of Resources for Topological Data Analysis in Bioinformatics](https://github.com/biobai/BioTDA/blob/52715e03fe8cfe1ee11eced06896f74e1e5b4f1a/README.md)
- [Topological Data Analysis and Its Application in Computer Vision](https://www.researchgate.net/publication/327702816_Topological_Data_Analysis_and_Its_Application_in_Computer_Vision)
- [Topological methods in computer vision](https://www.researchgate.net/publication/262276538_Topological_methods_in_computer_vision)
- [Topology and Geometry in Computer Vision](https://www.springer.com/gp/book/9783540674085)

### Deep Learning & Machine Learning

- [A Topology Layer for Machine Learning](https://arxiv.org/abs/1905.12200)
- [Architectures of Topological Deep Learning: A Survey on Topological Neural Networks](https://arxiv.org/abs/2304.10031) - Papillon, Sanborn, Hajij, Miolane.
- [Cellular Complex Networks: Beyond Graph Neural Networks](https://arxiv.org/abs/2010.00743) - Bodnar, Frasca, Wang, Otter, Montufar, Lio.
- [Empirical Evidence for Simply Connected Decision Regions in Image Classifiers](https://arxiv.org/abs/2605.06380) - Swaminathan, Akgün.
- [From Topological Data Analysis to Deep Learning: No Pain No Gain](https://towardsdatascience.com/from-tda-to-dl-d06f234f51d)
- [How TDA and Machine Learning Enhance Each Other](https://www.ayasdi.com/blog/bigdata/how-tda-and-machine-learning-enhance-each-other/)
- [Machine Learning Explanations with Topological Data Analysis](https://sauln.github.io/blog/tda_explanations/)
- [On Characterizing the Capacity of Neural Networks Using Algebraic Topology](https://openreview.net/forum?id=H11lAfbCW)
- [Topological Deep Learning: Going Beyond Graph Representations](https://arxiv.org/abs/2206.00606) - Hajij, Zamzmi, Papamarkou, et al.
- [Topological Machine Learning (and Graphs)](https://www.sthu.org/research/topmachinelearning/) - Research resources on topological approaches to machine learning and graphs.
- [Topological Methods for Machine Learning](http://topology.cs.wisc.edu/)
- [Using Topological Data Analysis to Understand the Behavior of Convolutional Neural Networks](https://www.ayasdi.com/blog/artificial-intelligence/using-topological-data-analysis-understand-behavior-convolutional-neural-networks/)

### Persistent Homology

- [A roadmap for the computation of persistent homology](https://epjdatascience.springeropen.com/articles/10.1140/epjds/s13688-017-0109-5#Sec34)
- [Practical Guide to Persistent Homology](http://www.mrzv.org/software/dionysus2/tutorial/index.html)

### Theory and Applications of TDA

- [A concrete application of Topological Data Analysis](https://towardsdatascience.com/a-concrete-application-of-topological-data-analysis-86b89aa27586)
- [A Guide to Data Science from mathematics](https://github.com/Hulalazz/A-_Guide_-to_Data_Sciecne_from_mathematics/blob/f42b92bb6a34f32d8c4e7afe98c9bdc889413688/TDA.md)
- [An Algebraic Geometry Perspective on Topological Data Analysis](https://sinews.siam.org/Details-Page/an-algebraic-geometry-perspective-on-topological-data-analysis)
- [Theory and applications of topological data analysis](https://datawarrior.wordpress.com/category/tda/)
- [Topological Data Analysis - A Very Short Introduction](https://medium.com/@varad.deshmukh/topological-data-analysis-a-very-short-introduction-611d3238a0bd)
- [Topological Data Analysis for Data Professionals](https://www.kdnuggets.com/2018/01/topological-data-analysis.html)

### Journals and Communities

- [appliedtopology.org](https://appliedtopology.org/) - Global community hub for applied and computational topology researchers with news, conferences, job postings, and software listings.
- [Journal of Applied and Computational Topology (JACT)](https://www.springer.com/journal/41468) - Peer-reviewed Springer journal dedicated to research bridging algebraic and computational topology with data science, engineering, and science.

### Related Awesome Lists

- [Awesome Algebraic Statistics](https://github.com/FatemehTarashi/awesome-algebraic-statistics) - Curated list of algebraic statistics tools and resources.
- [AwesomeTDA4NLP](https://github.com/adauchendu/awesometda4nlp) - Resources for topological data analysis in NLP.

## Events

- [Applied Algebraic Topology Research Network Calendar](https://appliedtopology.org/) - Community announcements for applied topology, TDA, workshops, schools, and related opportunities.
- [CG Week / Symposium on Computational Geometry](https://www.computational-geometry.org/cg-week/) - Annual computational geometry conference series; includes computational topology, topological data analysis, and related workshops.

### 2027

- [Jan. 19 - Jan. 22 | Topological Data Analysis and Industrial Mathematics | Kyushu University, Japan](https://joint.imi.kyushu-u.ac.jp/post-21190/)
- [Jan. 24 - Jan. 29 | Bridging Topology and Machine Learning for Data Science | BIRS, Banff, Canada](https://www.birs.ca/events/2027/5-day-workshops/27w5781)
- [Jun. | CG Week / SoCG 2027 | Bangalore, India](https://www.computational-geometry.org/cg-week/)
- [Jun. 28 - Jul. 2 | ATMCS 13 (Algebraic Topology: Methods, Computation and Science) | KTH, Stockholm, Sweden](https://appliedtopology.org/)
- [Jul. 19 - Jul. 23 | SIAM Conference on Applied Algebraic Geometry (AG27) | Osnabrück, Germany](https://www.siam.org/conferences-events/siam-conferences/ag27/)
- [Aug. 22 - Aug. 27 | Interactions of Topological Data Analysis and Combinatorial Topological Dynamics | BIRS, Banff, Canada](https://www.birs.ca/events/2027/5-day-workshops/27w5720)

### 2026

- [Jan. 4 - Jan. 7 | TDA @ JMM 2026 | Washington, DC, USA](https://appliedtopology.org/tda-jmm-2026/)
- [Feb. 2 - Feb. 6 | Topological Statistics, Data and Intelligence | Beijing, China](https://tsimf.tsinghua.edu.cn/info/1234/1206.htm)
- [Feb. 12 - Feb. 13 | Topological Data Analysis and Representation Theory 2026 | Tohoku University, Japan / Hybrid](https://www.tfc.tohoku.ac.jp/other-activity/7155.html)
- [Feb. 20 - Feb. 28 | OneMath World School: Topological Data Analysis and Applications | Chennai Mathematical Institute, India](https://www.cmi.ac.in/activities/kohli-centre/onemath-world-school-2026/)
- [Mar. 30 - Mar. 31 | H2O: Higher-Order Pattern-Discovery in High-Dimensional Data | Aarhus University, Denmark](https://appliedtopology.org/h2o-higher-order-pattern-discovery-in-high-dimensional-data-aarhus-university-denmark-march-30-31-2026/)
- [May. 18 - May. 21 | Foundations of Computational Geometry and Topology | ICERM, Providence, RI, USA](https://icerm.brown.edu/program/topical_workshop/tw-26-fcg)
- [May. 18 - May. 22 | Geometry, Topology and Machine Learning | Paris, France](https://sites.google.com/view/gtml26/)
- [Jun. 2 - Jun. 5 | CG Week / SoCG 2026 | Rutgers University, New Brunswick, NJ, USA](https://cgweek26.computational-geometry.org/)
- [Jun. 4 - Jun. 5 | Theory and Applications of Topological Data Analysis | Rutgers University, New Brunswick, NJ, USA](https://tda-socg2026.netlify.app/)
- [Jun. 8 - Jun. 12 | Jardine-Fest: Homotopy Theory, K-theory, and Topological Data Analysis | University of Western Ontario, Canada](https://appliedtopology.org/jardine-fest-at-university-of-western-ontario-june-8-12-2026/)
- [Jul. 9 - Jul. 18 | FoCM 2026 | Vienna, Austria](https://focm2026.univie.ac.at/)
- [Jul. 9 - Jul. 11 | FoCM Workshop: Computational Geometry and Topology | Vienna, Austria](https://focm2026.univie.ac.at/?page_id=1630)
- [Sep. 7 - Dec. 18 | Dual Trimester Program: Geometric Statistics: theory, application, and computation | Germany](https://www.mathematics.uni-bonn.de/him/programs/future/him-trimester-program-3-dtp-2026)
- [Sep. 28 - Oct. 2 | Persistent Homology and Applications in Topological Data | University of Bonn, Germany](https://math-events.uni-bonn.de/event/654/)

<details>
<summary>Past Events (2024–2025)</summary>

### 2025

- [Jan. 8 | AMS Special Session on Topological Data Analysis: Theory and Applications](https://jointmathematicsmeetings.org/meetings/national/jmm2025/2314_program_ss121.html)
- [Jun. 22 - Jun. 28 | Dynamics, Topology and Computations | Poland](https://dytocomp2025.matinf.uj.edu.pl/)
- [Jun. 30 - Jul. 4 | EWM-EMS Summer School: Stability in Topological Data Analysis | Sweden](https://www.mittag-leffler.se/activities/ewm-ems-summer-school-stability-in-topological-data-analysis/#program)
- [Aug. 25 - Aug. 29 | Workshop on Topological Data Analysis | Canada](http://www.fields.utoronto.ca/activities/25-26/neuroscience-TDA)
- [Nov. 2 | IEEE Workshop on Topological Data Analysis and Visualization | Austria](https://topoinvis-workshop.github.io/2025/program.html)
- [Nov. 10 - Nov. 14 | Workshop on Geometry, Topology, and Machine Learning (GTML) | Germany](https://www.mis.mpg.de/events/series/workshop-on-geometry-topology-and-machine-learning-gtml-2025)

### 2024

- [Jan. 30 - Feb. 2 | The 4th POSTECH MINDS Workshop on Topological Data Analysis and Machine Learning | Korea](https://sites.google.com/view/2024-tda-ml/home)
- [Feb. 7 - Apr. 1 | self-study group for textbook: "Computational Topology for Data Analysis" | zoom](https://www.erdosinstitute.org/programs/spring-2024/topological-data-analysis)
- [Mar. 21 - Mar. 22 | Workshop on Topological Data Analysis | India](https://cus.ac.in/images/content/dynamic/noti/2024/March/Workshop%20Poster.pdf)

</details>
