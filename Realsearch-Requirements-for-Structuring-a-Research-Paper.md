From The Realsearch Wiki

Below is a listing of the requirements for structuring a research paper that we have evolved in our group. The requirements provide information on what should be contained in the major sections of the paper and then some general principles. These requirements are aspects of a paper that are sure to get a comment from Dr. Williams or reading group if not followed properly. Also, following these requirements gives your paper a much higher chance of being accepted to a conference. Note that this page itself doesn't conform to the requirements it contains because it is an artifact developed for students by students (with the help of Dr. Williams).
Go and look at the papers published in the prior year so you can get a sense of the papers that are accepted at the venue -- whether the titles are catchy or serious, the structure of the paper, etc.

## Paper Sections
All full-length (e.g. 10 page) page conference papers and journal papers should have the following sections: 
>[Title](#Title), [Abstract](#Abstract), [Introduction](#Introduction), [Background/Related Work](#backgroundrelated-work), [Methodology](#research-methodology), [Technical Approach](), [Evaluation](), [Results](), [Limitations/Threats to Validity](#limitationsthreats-to-validity),  [Conclusions and Future Work](#conclusions-and-future-work),  [Acknowledgements](#acknowledgements),  [References](#references)

Shorter papers may omit some of these sections or combine them.
If a section header is not in the required list, consider renaming it to be specific to the paper. That is "Developing a Test Plan" instead of "Methodology". Self-documenting section headers allow the reader to more rapidly know what your method was as opposed to having to read the section entirely to understand your paper.

### Title
* Your title should grab attention, but also communicate the subject of your paper. When you are presenting at a conference, people skim the titles and, if interested, look at the abstract.
* Look at your goal statement for inspiration/hints for the title.
* The best titles are short and sweet, but are informative and not contrived.
* While you need to write a title early, it's likely you will finalize your title last.


### Abstract

Include all of the following in 1-2 sentences for each, in the following order:
  * Problem/motivation statement, also establishing the scope of the paper. Consider the first sentence being a motivation statement and the second sentence being a problem statement.
  * Research goal (in italics). Make sure your goal provides value to someone other than yourself and has practical relevance and value (preferably to the software industry) beyond an academic exercise. For example, rather than your goal being "To use singular value decomposition to . . ." the goal should be "To aid system designers reduce defects that escape to the field using singular value decomposition." The template is "to aid [stakeholder]to [stakeholder's goal] by [how to achieve goal]". The goal should be a bit above the halfway point.
  * Proposed approach for "solving" the problem.
  * What you did to try out/validate your suggested approach. Be specific on the evaluation method (e.g. statistical, case study, qualitative analysis) and numbers (e.g. 25 subjects, 15,000 lines of code).
  * The findings of your trial/validation. If possible, provide numbers and specifics (versus other techniques if possible).

Some additional guidelines:
  * Following the guidelines for writing a structured abstract can make the process very simple: [1] ([https://doi.org/10.1007/s10664-008-9075-7](https://doi.org/10.1007/s10664-008-9075-7))
  * Also, see Mary Shaw's "Writing Good Software Engineering Papers" for writing an abstract. [2] ([https://www.cs.cmu.edu/~Compose/shaw-icse03.pdf](https://www.cs.cmu.edu/~Compose/shaw-icse03.pdf))
  * Watch the length of your abstract, usually around 200 words but look at the provided template for the conference or journal. In cases where the abstract is 50-100 words, prioritize including the goal, what you did, and the results.
  * Many people people write the abstract last. It will generally write itself after the paper is done.
  * Abstract Questions: Use these questions to help formulate your abstract


### Introduction
Include all of the following:
* **Think about who your audience is** and write the paper (and this introduction!) to them.
* Consider starting with a interesting/compelling/non-obvious statement that your audience would agree with. Problem statement (1 paragraph _maximum_). Try to tie to a real world challenge, possibly even a specific event. The problem statement would have references substantiating the need for the work. This paragraph may change to be aligned to the specific conference you are submitting to. Make the technical challenges explicit.
* Research goal (in italics). Make sure your goal provides value to someone other than yourself and has practical relevance and value (preferably to the software industry) beyond an academic exercise. For example, rather than your goal being "To use singular value decomposition to . . ." the goal should be "To reduce defects that escape from the field . . . using singular value decomposition." Once you state your goal, make sure every time you express your goal you use the exact same wording, verbatim. The goal statement can be a macro in LaTex.
* NOTE: if you are writing an experience paper, you may not have a research objective.
* Proposed approach for "solving" the problem (2-3 paragraphs). Include high level research questions (as a bulleted list) to be solved. Consider these research questions in light of the goal-question-metric methodology. (See links for GQM references below in the Empirical study/trial/validation.) Tie the research questions to the problem statement. [The research questions can be a macro in LaTex.]
* What you did to try out/validate your suggested approach (1 paragraph) including an overview of your evaluation methodology and criteria.
* Provide the contribution of your paper. This is not a summary of your results but a higher level abstraction of the novel contribution of the work that you could have, in theory, written before you performed the actual work. Consider using a bulleted list.
* Finish with a short paragraph on the remaining structure of the paper (e.g. "In Section 2, we provide . . ."). You can skip this short paragraph for a short (2-4 page) paper.

Other suggestions:
* NOTE: You only need to have "In Section 2, we provide..." in the Introduction. You do not need to put this prose at the beginning of every Section.
* After the reader has read the introduction, he or she should completely understand (at a high level) what is to come in the paper.
* The introduction should be about two columns.
* After you are done writing your introduction, go back and look at it to see if you feel the intro is compelling. If you were a reader (or a reviewer) does this introduction make you want to read this paper?
* Consider writing the introduction after writing the majority of your paper, but at the very least revise the introduction and abstract after making changes to the body of the paper.
* The reality is that getting your paper accepted is as much about salesmanship as technical excellence and novelty. The reviewer will formulate an opinion of your paper by reading the introduction. Sell your paper and your work in contributing to solving a compelling problem.


### Background/Related Work
* Background is general knowledge in the domain or definitions that may be necessary to understand your paper for someone fairly new to the specific domain. You can expect the reader to understand software engineering, in general.
* Related work summarizes and/or compares to and contrast with other research results you are building upon. The background and related work should contain ***NO*** essential information about your research contribution that does not re-appear some place else in the paper. Pretend your reader will skip this section, because many of them will.
* You may combine these two sections (background and related work) or keep them separate -- the more background required for your reader, the more you should consider two sections.
* Combined, the background and related work should not exceed the third page. **Your new work should absolutely begin no later than on page four, and much better if it begins on page three.** (This rule is for the typical two-column, 10-12 page paper.)
* You should explain why each of the paragraphs in the background/related work matters to your paper and how your paper is different from the prior work. You'd typically do put this/these senences at the end of each subsection (sometimes as the last sentence(s) of each paragraph.) This will also help you eliminate tangentially related work from your paper.
* Unstated objective: you want to make the reviewers aware that you have read a certain paper.
* Trick of the trade: Consider looking at the program and/or examination committee listing to make sure you cite their relevant work.
* Define your terms. Consider putting definitions in footnotes (but don't have too many footnotes).
* Ensure your related work is current. While the introductory work may have been done 10-15+ years ago, be sure to also document what has been published in the last year or two.
* You might consider putting the related work after the results if you don't need the related work to explain what you did and if you are not building upon other work.


### Research Methodology
* Describe the methods you used, the research study environment, and the research subjects. Consider this as a cookbook for someone who is replicating what you did. Be as specific as possible given available space. Provide more information in a document such as a technical report if you have to provide too much information to enable replication.
* You should _not_ provide any research results, observations, or description of what happened in your study in this section -- only the framework for carrying it out.
* None of the aspects of your case study should be provided here. For example, if your case study was on Windows, this section should not mention Windows.
* Per Runeson provides some good Empirical Study References.

### Empirical study/trial/validation

* Specifically address goals/hypotheses from the introduction. Good to use a style that addresses the goals/hypotheses directly and systematically. The less you have to make your reader work, the better Here are three good examples of structuring a paper to address your goal/hypotheses directly. Particularly look at the use of the Goal/Question/Metric GQM Tech Report (https://www.cs.umd.edu/~mvz/handouts/gqm.pdf) paradigm in the J. Zheng paper:
  * Layman, L., Williams, L., Cunningham, L., Exploring Extreme Programming in Context: An Industrial Case Study , Agile Development Conference 2004, p. 32-41. [3] (https://collaboration.csc.ncsu.edu/laurie/Papers/ADC.pdf)
  * Katira, N., Williams, L., Wiebe, E., Miller, C., Balik, S., Gehringer, E., On Understanding Compatibility of Student Pair Programmers, ACM Technical Symposium on Computer Science Education (SIGCSE) 2004, Norfolk, VA, pp. 7-11. [4] (https://collaboration.csc.ncsu.edu/laurie/Papers/Compatibility.pdf)
  * Zheng, J., Williams, L., Snipes, W., Nagappan, N., Hudepohl, J., Vouk, M., On the Value of Static Analysis Tools for Fault Detection, IEEE Transactions on Software Engineering, Vol. 32, No., 4, pp. 240-253, April 2006. [5] (https://collaboration.csc.ncsu.edu/laurie/Papers/TSE-0197-0705-2.pdf)
* The best reference for GQM is: V. R. Basili and H. D. Rombach, “The TAME project: Towards improvement-oriented software environments,” Software Engineering, IEEE Transactions on, vol. 14, no. 6, pp. 758–773, 1988. Read the tech report for understanding, cite this paper. [6] (https://www.cs.umd.edu/~basili/publications/journals/J35.pdf)
* Make the distinction between data and analysis clear. One section should cover the data (in a section called Results), and another section should discuss the analysis/discussion of the results.

### Limitations/Threats to Validity
* You **must** have at least one such section. You may have such a section in your research methodology section and another in your results section.
* Don't be defensive, just state the facts.
* Consider the limitations as the disclaimer for your paper.
* Consider the variety of types of validity. Empirical Study References provides an overview of these validity types in this paper "Guidelines for conducting and reporting case study research in software engineering".


### Conclusions and Future Work
* The intro goes from a general problem to your specific research goal and hypotheses. The conclusion should go from specific to general.
* Writing about the general problem should provide a convenient transition for future work.
* Use the future work section to document your next ideas, and to provide a scope of your work.
* The conclusion and future work section should only be 2-4 paragraphs.
* For an experience report, you may sometimes replace the _conclusion_ section with a _summary_ or _lessons learned_ section.
* Don't over claim (such as the generality or the impact) your results. Reviewers hate it when papers unjustifiably claim to have a tremendous impact and can be satisfied with a smaller but substantiated contribution.


### Acknowledgements
* Acknowledge the source of research funding.
* Thank the Realsearch reading group for their extremely helpful suggestions.
* Thank specific people who went above and beyond to help with the research.
* If you have an NSF grant, you must put [verbatim]: "This work is supported in part by the National Science Foundation Grant No. [insert grant number]. Any opinions expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Science Foundation."


### References
* Be sure to adhere to the formatting standards provided by the conference or journal.
* Find a seminal reference on a topic (e.g. IEEE).
* Never cite a reference list you did not read or even set your eyes upon.
* Use the latest versions / editions of standards and books. However, if you do not have it, don't cite it. If you are using another work to justify/motivate your work, ensure that it is still appropriate and that situations have not changed. (e.g., don't cite a work done in 1980 that simulations are hard to code.)



## General Principles