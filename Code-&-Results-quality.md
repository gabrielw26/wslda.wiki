[[_TOC_]]
# Introduction
The priorities for W-SLDA Toolkit developers are as follows (from highest to lowest): 
1. Correctness of computation.
2. Performance.
3. User-friendly interface.

The highest priority is computational correctness, which is the fundamental issue in computational physics. The next one is performance, which points to programming techniques used for constructing the computational engine  (it is written using C+CUDA+MPI). 

# W-SLDA Toolkit quality

Within W-SLDA Toolkit, we apply the following strategies to ensure a high level of confidence in the computation correctness:

## Level 1: Inspection of the results
It is the most standard method (and in many groups, the only one). Namely,<br>
&nbsp;&nbsp;&nbsp;_results are correct if they look to be correct_.<br>
While it may look like a weak method of testing computation correctness, it works very well in practice. Typically, we know what to expect as the results (more or less), at least at the level of qualitative behavior. Physics is equipped with various methods, experiments, etc., and making extensive comparisons with them leads to identifying discrepancies (if present). From the implementation point of view, the W-SLDA Toolkit delivers extensive support for results analysis.

Actions taken within the W-SLDA Toolkit to support the level 1 quality checks:
* [W-data format](https://gitlab.fizyka.pw.edu.pl/wtools/wdata): conceptually easy data format that allows a variety of tools/languages to be used for data analysis.
* [Integration with VisIt](https://gitlab.fizyka.pw.edu.pl/wtools/wdata/-/wikis/Visit-integration): advanced platform for data visualisation & analysis. 
* [Auxiliary tools & Extensions](https://gitlab.fizyka.pw.edu.pl/wtools/wslda/-/wikis/home#extensions): we provide various examples of tested codes for data analysis.  

## Level 2: Internal tests

While Level 1 actions are sufficient to detect most of the errors in results at the qualitative level, they are not sufficient to ensure the correctness of the code computation at the quantitative level. [Lubarsky's Law](https://en.wikipedia.org/wiki/Software) says<br> 
&nbsp;&nbsp;&nbsp;_every program has at least one more bug_, <br> 
thus, testing is an endless process that must be executed routinely. 
Developers of the W-SLDA Toolkit constantly seek cases that can be used as test cases. 

Actions taken within the W-SLDA Toolkit to support the level 2 quality checks:
* [Testsuite](https://gitlab.fizyka.pw.edu.pl/wtools/wslda/-/wikis/Testsuite): an automated system of executing test cases that checks the correctness of computation at the quantitative level. The automatic tests are executed routinely after each new commit to the main engine of the code. Presently, more than 300 test cases are implemented. 

## Level 3: Open-source & Transparency
The review process by external researchers is a crucial aspect of science. It is standard practice in the case of scientific publication. In the context of scientific codes, it is less popular since it requires you to make your code available to others. However, we also observe that open-source/access movement gets stronger with time in computational physics. It is the next-level method that supports the implementation of high-quality code. It steams from Linus's law:<br> 
&nbsp;&nbsp;&nbsp;_given enough eyeballs, all bugs are shallow_.

Actions taken within the W-SLDA Toolkit to support the level 3 quality checks:
* The [W-SLDA Toolkit](https://wslda.fizyka.pw.edu.pl/) is open-source code.
* [Results reproducibility](https://gitlab.fizyka.pw.edu.pl/wtools/wslda/-/wikis/Results%20reproducibility): Together with publications, we deliver reproducibility packs. Using them, a researcher may inspect the computation process from beginning to end. For example, see [ 	arXiv:2201.07626](https://arxiv.org/abs/2201.07626).

# Links to interesting articles related to code & results quality 
* [Does your code stand up to scrutiny?](https://www.nature.com/articles/d41586-018-02741-4)
* [David A. W. Soergel, Rampant software errors may undermine scientific results](https://f1000research.com/articles/3-303/v2)
* [Zeeya Merali, Computational science: ...Error](https://www.nature.com/articles/467775a)
* [Jeffrey M. Perkel, How to fix your scientific coding errors](https://www.nature.com/articles/d41586-022-00217-0)
