From The Realsearch Wiki

Below is a listing of the requirements for structuring a research paper that we have evolved in our group. The requirements provide information on what should be contained in the major sections of the paper and then some general principles. These requirements are aspects of a paper that are sure to get a comment from Dr. Williams or reading group if not followed properly. Also, following these requirements gives your paper a much higher chance of being accepted to a conference. Note that this page itself doesn't conform to the requirements it contains because it is an artifact developed for students by students (with the help of Dr. Williams).
Go and look at the papers published in the prior year so you can get a sense of the papers that are accepted at the venue -- whether the titles are catchy or serious, the structure of the paper, etc.

## Paper Sections
All full-length (e.g. 10 page) page conference papers and journal papers should have the following sections: 
>[Title](#Title), [Abstract](#Abstract), [Introduction](#Introduction), [Background and/or Related Work](), [Methodology](), [Technical Approach](), [Evaluation](), [Results](), [Limitations or Threats to Validity](),  [Conclusions and Future Work](),  [Acknowledgements](),  [References]()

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





