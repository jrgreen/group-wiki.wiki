### Manuscript preparation

- Scientific colormaps: http://www.fabiocrameri.ch/colourmaps.php
- LaTeX advice: https://github.com/dspinellis/latex-advice
- How we assign credit for contributions to papers: https://credit.niso.org/

### A sample paper
Copy and paste the lines below in a LaTex editor of your choice and start writing your paper. 
***
```
\documentclass[prl,aps,reprint,noshowpacs,superscriptaddress,floatfix,letterpaper,longbibliography]{revtex4-2}
\usepackage{amsmath,amssymb,amsbsy,amsfonts,amsthm,bbm,bm,mathtools,mathrsfs}
\usepackage{color}
\usepackage{physics}
\usepackage{xfrac}
\usepackage[dvipsnames]{xcolor}
\definecolor{LapisLazuli}{RGB}{47, 102, 169}
\usepackage[colorlinks=true,citecolor=LapisLazuli,linkcolor=LapisLazuli,urlcolor=LapisLazuli]{hyperref}
\usepackage{empheq}
\usepackage{pgfplots}
\usepackage{stackengine}
\usepackage{relsize}
\usepackage[inline]{enumitem}
\usepackage[normalem]{ulem}
\usepackage{comment}
\usepackage{import}
\usepackage[english]{babel}

\begin{document}
\title{Paper title here} 
	
\author{Author's name}
\author{Jason~R.~Green}
\email[]{jason.green@umb.edu}
\affiliation{Department of Chemistry,\
University of Massachusetts Boston,\
Boston, MA 02125
}

\affiliation{Department of Physics,\
University of Massachusetts Boston,\
Boston, MA 02125
	}
\date{\today}
	
\begin{abstract}	
Abstract goes here.
\end{abstract}
\maketitle

\section{Introduction}

Introduction here
\section{Results}

Placeholder for results
\section{Conclusions}

Conclude the paper

\end{document}
```
### Scientific writing

- [Novelist Cormac McCarthy’s tips on how to write a great science paper](https://www.nature.com/articles/d41586-019-02918-5) ([pdf](https://github.com/s/d41586-019-02918-5.pdf))
- Whitesides’ group ([pdf](https://github.com/s/Whitesides_writing_res_paper.pdf))
- [Weitz Lab](https://weitzlab.seas.harvard.edu/files/weitzlab/files/131.5_weitzlab_guide_to_good_paper_writing_10-2012.pdf) ([pdf](https://github.com/s/1315_weitzlab_guide_to_good_paper_writing_10-2012.pdf))

### Gibbs
- [Sample Job Script](https://www.umb.edu/rc/hpc/gibbs/gibbs_scripts)
- To specify job script to run on a particular node, in Job Script (the .sh file) add this directive: <br>
#SBATCH --nodelist=node_name (e.g. #SBATCH --nodelist=gibbs16)
- To specify job script to run with a particular partition add this directive to the Job Script (the .sh file): <br>
#SBATCH --gres=gpu:partition_name:number_of_GPUS (e.g. #SBATCH --gres=gpu:GTX980:4)
- To list all nodes, node names and their statuses run this command on the command line: sinfo
- For other commands such as stopping jobs or analyzing past jobs see [University of Colorado Boulder's Page on Slurm Commands](https://curc.readthedocs.io/en/latest/running-jobs/slurm-commands.html)
- Gibbs uses Slurm to manage the GPUs, if your problem is not solved with the above advice, try searching for your problem with a keyword of Slurm on Stack Overflow or Google.