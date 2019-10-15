All full-length (e.g. 10 page) page conference papers and journal papers should have the following sections: 

[Title](#Title), [Abstract](#Abstract), [Introduction](#Introduction), [Background/Related Work](#backgroundrelated-work), [Methodology](#research-methodology), [Technical Approach, Evaluation, Results](#empirical-studytrialvalidation), [Limitations/Threats to Validity](#limitationsthreats-to-validity),  [Conclusions and Future Work](#discussionconclusions-and-future-work),  [Acknowledgements](#acknowledgements),  [References](#references)

Shorter papers may omit some of these sections or combine them.
If a section header is not in the required list, consider renaming it to be specific to the paper. That is "Developing a Test Plan" instead of "Methodology". Self-documenting section headers allow the reader to more rapidly know what your method was as opposed to having to read the section entirely to understand your paper.


## Page Contents
> * [Title](#Title)
> * [Abstract](#Abstract)
> * [Introduction](#Introduction)
> * [Background/Related Work](#backgroundrelated-work)
> * [Ethical Considerations](#Ethical-Considerations)
> * [Methodology](#research-methodology)
> * [Empirical study/trial/validation (Technical Approach, Evaluation, Results)](#empirical-studytrialvalidation-technical-approach-evaluation-results)
> * [Limitations/Threats to Validity](#limitationsthreats-to-validity)
> * [Conclusions and Future Work](#discussionconclusions-and-future-work)
> * [Acknowledgements](#acknowledgements)
> * [References](#references)

## Title
* Your title should grab attention, but also communicate the subject of your paper. When you are presenting at a conference, people skim the titles and, if interested, look at the abstract. 
* Be specific. Use keywords that might attract the attention of the most qualified reviewers for your paper. E.g. "requirements engineering" (at ICSE, not RE) or "multi-agent systems" (at most of the venues we submit papers to).
* Look at your goal statement for inspiration/hints for the title.
* The best titles are short and sweet, but are informative and not contrived.
* While you need to write a title early, it's likely you will finalize your title last.



## Abstract
An abstract is a brief but sharp summary of the whole paper. The flow of the abstract is:
Context -> Problem -> Goal -> Methodology -> Results -> Conclusion. 

Include all of the following in 1-2 sentences for each, in the following order:
  * Motivation/problem statement, also establishing the scope of the paper. Consider the first sentence being a motivation statement and the second sentence being a problem statement.
  * Research goal (in italics). Make sure your goal provides value to someone other than yourself and has practical relevance and value (preferably to the software industry) beyond an academic exercise. For example, rather than your goal being "To use singular value decomposition to . . ." the goal should be "To aid system designers reduce defects that escape to the field using singular value decomposition." The template is "to aid [stakeholder]to [stakeholder's goal] by [how to achieve goal]". The goal should be a bit above the halfway point.
  * Proposed approach for "solving" the problem.
  * What you did to try out/validate your suggested approach. Be specific on the evaluation method (e.g. statistical, case study, qualitative analysis) and numbers (e.g. 25 subjects, 15,000 lines of code).
  * The findings of your trial/validation. If possible, provide numbers and specifics (versus other techniques if possible).


Some additional guidelines:
  * Following the guidelines for writing a structured abstract can make the process very simple: [1] ([https://doi.org/10.1007/s10664-008-9075-7](https://doi.org/10.1007/s10664-008-9075-7))
  * Also, see Mary Shaw's "Writing Good Software Engineering Papers" for writing an abstract. [2] ([https://www.cs.cmu.edu/~Compose/shaw-icse03.pdf](https://www.cs.cmu.edu/~Compose/shaw-icse03.pdf))
  * Watch the length of your abstract, usually around 200 words but look at the provided template for the conference or journal. In cases where the abstract is 50-100 words, prioritize including the goal, what you did, and the results.
  * Many people write the abstract last. It will generally write itself after the paper is done.


## Introduction
Include all of the following:
* **Think about who your audience is** and write the paper (and this introduction!) to them.
* Consider starting with a interesting/compelling/non-obvious statement that your audience would agree with. Problem statement (1 paragraph _maximum_). Try to tie to a real world challenge, possibly even a specific event. The problem statement would have references substantiating the need for the work. This paragraph may change to be aligned to the specific conference you are submitting to. Make the technical challenges explicit.
* Research goal (in italics). Make sure your goal provides value to someone other than yourself and has practical relevance and value (preferably to the software industry) beyond an academic exercise. For example, rather than your goal being "To use singular value decomposition to . . ." the goal should be "To reduce defects that escape from the field . . . using singular value decomposition." Once you state your goal, make sure every time you express your goal you use the exact same wording, verbatim. The goal statement can be a macro in LaTex.
* Proposed approach for "solving" the problem (2-3 paragraphs). Include high level research questions (as a bulleted list) to be solved. Consider these research questions in light of the goal-question-metric methodology. (See links for GQM references below in the Empirical study/trial/validation.) Tie the research questions to the problem statement. [The research questions can be a macro in LaTeX.]
* What you did to try out/validate your suggested approach (1 paragraph) including an overview of your evaluation methodology and criteria.
* Provide the contribution of your paper. This is not a summary of your results but a higher level abstraction of the novel contribution of the work that you could have, in theory, written before you performed the actual work. Consider using a bulleted list.
* Finish with a short paragraph on the remaining structure of the paper (e.g. "In Section 2, we provide . . ."). You can skip this short paragraph for a short (2-4 page) paper.

Other suggestions:
* NOTE: You only need to have "In Section 2, we provide..." in the last paragraph of the Introduction. You do not need to put this prose at the beginning of every Section.
* After the reader has read the introduction, he or she should completely understand (at a high level) what is to come in the paper.
* The introduction should be about two columns.
* After you are done writing your introduction, go back and look at it to see if you feel the intro is compelling. If you were a reader (or a reviewer) does this introduction make you want to read this paper?
* Consider writing the introduction after writing the majority of your paper, but at the very least revise the introduction and abstract after making changes to the body of the paper.
* The reality is that getting your paper accepted is as much about salesmanship as technical excellence and novelty. The reviewer will formulate an opinion of your paper by reading the introduction. Sell your paper and your work in contributing to solving a compelling problem.
* **Make the novelty of your research clear in the introduction** (how you do this varies based on your study and area of research).

## Background/Related Work
* Background is general knowledge in the domain or definitions that may be necessary to understand your paper for someone fairly new to the specific domain. You can expect the reader to understand software engineering, in general.
* Related work summarizes and/or compares to and contrast with other research results you are building upon. The background and related work should contain ***NO*** essential information about your research contribution that does not re-appear some place else in the paper. Pretend your reader will skip this section, because many of them will.
* You may combine these two sections (background and related work) or keep them separate -- the more background required for your reader, the more you should consider two sections.
* Combined, the background and related work should not exceed the third page. **Your new work should absolutely begin no later than on page four, and much better if it begins on page three.** (This rule is for the typical two-column, 10-12 page paper.)
* You should explain why each of the paragraphs in the background/related work matters to your paper and how your paper is different from the prior work. You'd typically do put this/these sentence(s) at the end of each subsection (sometimes as the last sentence(s) of each paragraph). This will also help you eliminate tangentially related work from your paper.
* Unstated objective: you want to make the reviewers aware that you have read a certain paper.
* Trick of the trade: Consider looking at the program and/or examination committee listing to make sure you cite their relevant work.
* Define your terms. Consider putting definitions in footnotes (but don't have too many footnotes).
* Ensure your related work is current. While the introductory work may have been done 10-15+ years ago, be sure to also document what has been published in the last year or two.
* You might consider putting the related work after the results if you don't need the related work to explain what you did and if you are not building upon other work. This may also be helpful if related work can be used to help explain your results in the discussion/conclusion.
* You may consider splitting this into two sections, one called containing information necessary to understand the methodology, and a separate section for "Related Work" that is comparable to your paper, but not necessary to understand it. If the information in a section is crucial to understanding the paper, the section should not be labeled "Background". "Preliminaries" or another title would be better.

## Ethical Considerations
Ethical Considerations (e.g. IRB Approval, whether fair payments were made to subjects, vulnerability disclosure practices) should be highlighted. As of Fall 2019, Ethical Considerations are increasingly given their own section or subsection. Be a good person. Make a point of doing ethical research.

## Research Methodology
* Describe the methods you used, the research study environment, and the research subjects. Consider this as a cookbook for someone who is replicating what you did. Be as specific as possible given available space. Provide more information in a document such as a technical report if you have to provide too much information to enable replication.
* You should _not_ provide any research results, observations, or description of what happened in your study in this section -- only the framework for carrying it out.
* None of the aspects of your case study should be provided here. For example, if your case study was on Windows, this section should not mention Windows.
* Per Runeson provides some good Empirical Study References.
* As with the subsequent sections, this section should be organized based on your goals/hypotheses/research questions.

## Empirical study/trial/validation (Technical Approach, Evaluation, Results)
* How the Methodology, Technical Approach, Evaluation, and Results sections are organized may vary based on the goals of your study. For example, a short survey-based study may only have sections for Methodology, Technical Approach, and Results. For some papers "Study Design" may be used as a section or sub-section heading.
* Specifically address goals/hypotheses/research questions from the introduction. Use a style that addresses the goals/hypotheses directly and systematically (e.g. each research question as a subsection of the methodology). The less you have to make your reader work, the better Here are three good examples of structuring a paper to address your goal/hypotheses/research questions directly. Particularly look at the use of the Goal/Question/Metric GQM Tech Report (https://www.cs.umd.edu/~mvz/handouts/gqm.pdf) paradigm in the J. Zheng paper:
  * Layman, L., Williams, L., Cunningham, L., Exploring Extreme Programming in Context: An Industrial Case Study , Agile Development Conference 2004, p. 32-41. [3] (https://collaboration.csc.ncsu.edu/laurie/Papers/ADC.pdf)
  * Katira, N., Williams, L., Wiebe, E., Miller, C., Balik, S., Gehringer, E., On Understanding Compatibility of Student Pair Programmers, ACM Technical Symposium on Computer Science Education (SIGCSE) 2004, Norfolk, VA, pp. 7-11. [4] (https://collaboration.csc.ncsu.edu/laurie/Papers/Compatibility.pdf)
  * Zheng, J., Williams, L., Snipes, W., Nagappan, N., Hudepohl, J., Vouk, M., On the Value of Static Analysis Tools for Fault Detection, IEEE Transactions on Software Engineering, Vol. 32, No., 4, pp. 240-253, April 2006. [5] (https://collaboration.csc.ncsu.edu/laurie/Papers/TSE-0197-0705-2.pdf)
* The best reference for GQM is: V. R. Basili and H. D. Rombach, “The TAME project: Towards improvement-oriented software environments,” Software Engineering, IEEE Transactions on, vol. 14, no. 6, pp. 758–773, 1988. Read the tech report for understanding, cite this paper. [6] (https://www.cs.umd.edu/~basili/publications/journals/J35.pdf)
* Make the distinction between data and analysis clear. One section should cover the data (in a section called Results), and another section should discuss the analysis/discussion of the results.
* A researcher should be able to reproduce the study once he or she has read the paper. I repeat, **a researcher should be able to reproduce the study once he or she has read the paper**. Some conferences have additional requirements for reproducibility. E.g. [FSE's Open Science policy](https://esec-fse19.ut.ee/calls/open-science-guidelines/) requires using an archival site such as [figshare](https://figshare.com/) or [zenodo](https://zenodo.org/)
* If performing a survey or other study involving human participants, collect appropriate demographic data and include it in the Technical Approach, Evaluation, or similar to the extent possible while maintaining participants' privacy.

## Limitations/Threats to Validity
* You **must** have at least one such section. This is usually a separate section near the end of the paper, but if the limitations are particularly likely to be noticed by reviewers then they should be discussed earlier such as in a sub-section of your research methodology section with additional information in your results section. 
* Don't be defensive, just state the facts.
* Consider the limitations as the disclaimer for your paper.
* Consider the variety of types of validity. Empirical Study References provides an overview of these validity types in this paper "Guidelines for conducting and reporting case study research in software engineering".
* Consider organizing this section as following: construct validity, conclusion validity, internal validity, and external validity. What content will go to each subsection can be based on the criteria mentioned in ['Experimentation in Software Engineering' (book)](https://catalog.lib.ncsu.edu/catalog/NCSU2701762).
* Mention steps that you took to mitigate threats to validity (even if the mitigation seems to completely meets the threat). This shows that you have thought about the study design.


## Discussion/Conclusions and Future Work
* Discussion may be a separate section from the Conclusion. In this case, the Conclusion is generally short (2-3 paragraphs at most).
* The intro goes from a general problem to your specific research goal and hypotheses. The conclusion should go from specific to general.
* Include your contributions, but this section should NOT simply be a word-for-word reiteration of the introduction.
* Writing about the general problem should provide a convenient transition for future work.
* Use the future work section to document your next ideas, and to provide a scope of your work.
* The conclusion and future work section should only be 2-4 paragraphs.
* For an experience report, you may sometimes replace the _conclusion_ section with a _summary_ or _lessons learned_ section.
* Don't over claim (such as the generality or the impact) your results. Reviewers hate it when papers unjustifiably claim to have a tremendous impact and can be satisfied with a smaller but substantiated contribution.


## Acknowledgements
* Acknowledge the source of research funding.
* Thank the Realsearch reading group for their extremely helpful suggestions.
* Thank specific people who went above and beyond to help with the research.
* If you have an NSF grant, you must put [verbatim]: "This work is supported in part by the National Science Foundation Grant No. [insert grant number]. Any opinions expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Science Foundation."


## References
* Be sure to adhere to the formatting standards provided by the conference or journal.
* Find a seminal reference on a topic (e.g. IEEE).
* Never cite a reference list you did not read or even set your eyes upon.
* Use the latest versions / editions of standards and books. However, if you do not have it, don't cite it. If you are using another work to justify/motivate your work, ensure that it is still appropriate and that situations have not changed. (e.g., don't cite a work done in 1980 that simulations are hard to code.)
* Be aware of the number/percentage of your references that come from "minor" venues (e.g. obscure workshops) as compared to "top tier" venues (e.g. ICSE, TSE). You should always cite papers with sound research that are most relevant to your topic, regardless of the source. That said, mostly citing obscure papers from obscure authors published through obscure venues may raise red flags, particularly if your area is well-established (e.g. static analysis tools)
* Be aware of of criticism that has arisen over previous work, especially if the authors of the original work have criticized their own paper

