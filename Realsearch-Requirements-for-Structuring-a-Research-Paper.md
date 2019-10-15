From The Realsearch Wiki

Below is a listing of the requirements for structuring a research paper that we have evolved in our group. The requirements provide information on what should be contained in the major sections of the paper and then some general principles. These requirements are aspects of a paper that are sure to get a comment from Dr. Williams or reading group if not followed properly. Also, following these requirements gives your paper a much higher chance of being accepted to a conference. Note that this page itself doesn't conform to the requirements it contains because it is an artifact developed for students by students (with the help of Dr. Williams).
Go and look at the papers published in the prior year so you can get a sense of the papers that are accepted at the venue -- whether the titles are catchy or serious, the structure of the paper, etc.

>## Contents
>* [Paper Sections](#paper-sections)
>   * [Title](#Title)
>   * [Abstract](#Abstract)
>   * [Introduction](#Introduction)
>   * [Background/Related Work](#backgroundrelated-work)
>   * [Methodology](#research-methodology)
>   * [Empirical study/trial/validation (Technical Approach, Evaluation, Results)](#empirical-studytrialvalidation-technical-approach-evaluation-results)
>   * [Limitations/Threats to Validity](#limitationsthreats-to-validity)
>   * [Conclusions and Future Work](#conclusions-and-future-work)
>   * [Acknowledgements](#acknowledgements)
>   * [References](#references)
>* [General Principles](#general-principles)
>* [Making Your Paper Shorter](#making-your-paper-shorter)
>* [Formatting](#formatting)

## Paper Sections
All full-length (e.g. 10 page) page conference papers and journal papers should have the following sections: 

[Title](#Title), [Abstract](#Abstract), [Introduction](#Introduction), [Background/Related Work](#backgroundrelated-work), [Methodology](#research-methodology), [Technical Approach, Evaluation, Results](#empirical-studytrialvalidation), [Limitations/Threats to Validity](#limitationsthreats-to-validity),  [Conclusions and Future Work](#conclusions-and-future-work),  [Acknowledgements](#acknowledgements),  [References](#references)

Shorter papers may omit some of these sections or combine them.
If a section header is not in the required list, consider renaming it to be specific to the paper. That is "Developing a Test Plan" instead of "Methodology". Self-documenting section headers allow the reader to more rapidly know what your method was as opposed to having to read the section entirely to understand your paper.

### Title
* Your title should grab attention, but also communicate the subject of your paper. When you are presenting at a conference, people skim the titles and, if interested, look at the abstract.
* Look at your goal statement for inspiration/hints for the title.
* The best titles are short and sweet, but are informative and not contrived.
* While you need to write a title early, it's likely you will finalize your title last.
* Try to not write a generic title. Be as specific in possible. Try to use keywords that might attract the attention of the most qualified reviewers for your paper. E.g. "requirements engineering" or "normative multi-agent systems".



### Abstract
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


### Introduction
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
* Make the novelty clear in the introduction (how you do this varies based on your study and area of research).


### Background/Related Work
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

### Ethical Considerations
Ethical Considerations (e.g. IRB Approval, whether fair payments were made to subjects, vulnerability disclosure practices) should be highlighted. Possibly in a separate section

### Research Methodology
* Describe the methods you used, the research study environment, and the research subjects. Consider this as a cookbook for someone who is replicating what you did. Be as specific as possible given available space. Provide more information in a document such as a technical report if you have to provide too much information to enable replication.
* You should _not_ provide any research results, observations, or description of what happened in your study in this section -- only the framework for carrying it out.
* None of the aspects of your case study should be provided here. For example, if your case study was on Windows, this section should not mention Windows.
* Per Runeson provides some good Empirical Study References.
* As with the subsequent sections, this section should be organized based on your goals/hypotheses/research questions.

### Empirical study/trial/validation (Technical Approach, Evaluation, Results)

* Specifically address goals/hypotheses/research questions from the introduction. Good to use a style that addresses the goals/hypotheses directly and systematically. The less you have to make your reader work, the better Here are three good examples of structuring a paper to address your goal/hypotheses/research questions directly. Particularly look at the use of the Goal/Question/Metric GQM Tech Report (https://www.cs.umd.edu/~mvz/handouts/gqm.pdf) paradigm in the J. Zheng paper:
  * Layman, L., Williams, L., Cunningham, L., Exploring Extreme Programming in Context: An Industrial Case Study , Agile Development Conference 2004, p. 32-41. [3] (https://collaboration.csc.ncsu.edu/laurie/Papers/ADC.pdf)
  * Katira, N., Williams, L., Wiebe, E., Miller, C., Balik, S., Gehringer, E., On Understanding Compatibility of Student Pair Programmers, ACM Technical Symposium on Computer Science Education (SIGCSE) 2004, Norfolk, VA, pp. 7-11. [4] (https://collaboration.csc.ncsu.edu/laurie/Papers/Compatibility.pdf)
  * Zheng, J., Williams, L., Snipes, W., Nagappan, N., Hudepohl, J., Vouk, M., On the Value of Static Analysis Tools for Fault Detection, IEEE Transactions on Software Engineering, Vol. 32, No., 4, pp. 240-253, April 2006. [5] (https://collaboration.csc.ncsu.edu/laurie/Papers/TSE-0197-0705-2.pdf)
* The best reference for GQM is: V. R. Basili and H. D. Rombach, “The TAME project: Towards improvement-oriented software environments,” Software Engineering, IEEE Transactions on, vol. 14, no. 6, pp. 758–773, 1988. Read the tech report for understanding, cite this paper. [6] (https://www.cs.umd.edu/~basili/publications/journals/J35.pdf)
* Make the distinction between data and analysis clear. One section should cover the data (in a section called Results), and another section should discuss the analysis/discussion of the results.
* Make sure reproducibility is clear
* If performing a survey or other study involving human participants, collect appropriate demographic data and include it in the Technical Approach, Evaluation, or similar to the extent possible while maintaining participants' privacy.

### Limitations/Threats to Validity
* You **must** have at least one such section. This is usually a separate section near the end of the paper, but if the limitations are particularly likely to be noticed by reviewers then they should be discussed earlier such as in a sub-section of your research methodology section with additional information in your results section. 
* Don't be defensive, just state the facts.
* Consider the limitations as the disclaimer for your paper.
* Consider the variety of types of validity. Empirical Study References provides an overview of these validity types in this paper "Guidelines for conducting and reporting case study research in software engineering".
* Consider organizing this section as following: construct validity, conclusion validity, internal validity, and external validity. What content will go to each subsection can be based on the criteria mentioned in ['Experimentation in Software Engineering' (book)](https://catalog.lib.ncsu.edu/catalog/NCSU2701762).
* Mention steps that you took to mitigate threats to validity (even if the mitigation seems to completely meets the threat). This shows that you have thought about the study design.


### Discussion/Conclusions and Future Work
* Discussion may be a separate section from the Conclusion. In this case, the Conclusion is generally short (2-3 paragraphs at most).
* The intro goes from a general problem to your specific research goal and hypotheses. The conclusion should go from specific to general.
* Include your contributions, but this section should NOT simply be a word-for-word reiteration of the introduction.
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
* Be aware of the number/percentage of your references that come from "minor" venues (e.g. workshops) as compared to "major" venues (e.g. ICSE, major journals).
* Be aware of of criticism that has arisen over previous work, especially if the authors of the original work have 



## General Principles
* Strive for simplicity and clear presentation. If you are having a difficult time putting together a sentence to say something, then you're probably trying too hard.
* Don't start sentences with "This is", "It is", "There are".
* Do not use contractions or colloquialisms.
* Avoid the use of passive verbs (Microsoft Word will point these out to you.) Passive Voice ([https://writingcenter.unc.edu/handouts/passive-voice/](https://writingcenter.unc.edu/handouts/passive-voice/)) . The zombie test: If you can insert 'by zombies' after the verb, you have the passive voice.(legacy: Pat Morrison)
* Do not use emotional/unscientific words, such as extremely or dramatically or hopefully or believe. Avoid adverbs in general that end in "-ly". Even avoid using the word "very" or "extremely" (legacy: Mark Sherriff).
* Use parallel structure in your sentence structure and your organization. For example, if you are talking about three things, always talk about them in the same order (legacy: Sarah Heckman).
* When you are done with your paper, go back and ask yourself, "What is my point?" Go back through the paper and see if you think an objective person who hasn't spent the last four months on the paper will "get it." (legacy: Lucas Layman)
* Look at the program committee (for a conference paper) or the editorial board (for a journal) and be extra generous about citing the work of these people.
* Only define an acronym if you will use it more than once. Once you define your acronyms, use them throughout your paper -- do not go back and forth in between the word and the acronym. Exceptions: The abstract is a stand alone thing so if you define an acronym in the abstract, you have to redefine in the paper. Don't define an acronym in the abstract unless you use it more than once. Also, use the full words in your objective/goal statement.
* Be gentle about criticism in your paper. Assume the person you want to criticize is a reviewer of your paper (he or she quite likely could be!) It's better to say "We build upon the work of . . . " than to imply they didn't do a good job.
* You cannot have a Section x.1 without a Section x.2 (e.g. 4.1 without a 4.2).
* The word data is the plural form of datum. Therefore, "These data are...", "The data show..." (legacy: Michael Gegick)
* Spell out the numbers one through nine. All other numbers can be written numerically. However, if a sentence has a number greater than 9 then that has to be written numerically then all numbers in that sentence (less that ten) are written numerically.
* Use specific numbers when possible (industrial partner/sponsor may limit what you can say). Don't say "we examined over 200 files" instead say exactly how many. Don't say "many" or "most" or "several" ... say the number or percentage of occurrence.
* Include the experimental/alternative hypothesis and be sure to include the null hypothesis, too, even though you think it is obvious.
* Never use the word "prove" in an empirical paper. We cannot *prove* anything with the empirical method that we typically use.
* Do not use words interchangeably. Example, do not say static analysis "alerts" then later write static analysis "warnings." Stick with one or the other. In the related work section, use the terminology from your paper even if the author you are citing uses another word.
* Avoid subjective attributes, such as "easy". You really cannot measure ease or other subjective concepts. "False positive" and "false negative" are more clear than "Type I" and "Type II" ... and we are striving for clarity.
* Do not say "...in an ideal setting." No ideal setting ever exists, so do not compare to it.
* Avoid anthropomorphisms - Attribution of human motivation, characteristics, or behavior to inanimate objects, animals, or natural phenomena. E.g. statistical analyses do not do anything of their own accord. They must be applied by a researcher
* Do not say "obviously" or "clearly" or "simply" which are insulting to the reader for whom what you are saying is not obvious or clear or simple. Obviously.
* Do not use phrases like "in order to" and "based on." They're just filler.
* Do not say you "attempt to" or "try to" or "plan to." "Do, or do not. There is no 'try.'" -- Jedi Master Yoda 
* You cannot take a figure or a table from someone else's paper and put it in your paper -- this is a copyright infringement. You can take their figure or table and adapt it and put "adapted from [x]" in the caption. You cannot even copy your own figures from another paper since you have relinquished the copyright to your own figure.
* It's not *nice* to make the reader go to a different source to read something so they can understand your paper (i.e. the paper should be self-contained).
* For reference: e.g. means "for example" and i.e. means "that is". Neither one of these needs to be followed by a comma.
* Don't have too many footnotes.
* Put definitions inline to an informational sentence, when possible (e.g. "Static analyzers, tools that developers use ..., are ...").
* Don't self-plagiarize. If you are invited to extend an earlier paper, the guideline is that one paper must be a minimum of 30% different from your own earlier paper. However, recognize that unless you have been invited to extend an earlier paper, a 70% verbatim copy of an earlier paper would surely be rejected.
* Always cite your earlier work that is relevant to the paper at hand.
* Explain what is important from figures and tables. Don't expect your reader to pull out the same conclusions you have.
* Ideally, you should have presented enough information/details such that a reader can duplicate your work. Avoid semicolons to join two complete sentences (thereby creating a run-on sentence).
* Don't use more than two "and"s in the same sentence. (legacy Maria Riaz)
* Sentences should generally not exceed four physical lines. Paragraphs should contain more than two sentences but not many more than six sentences.
* Avoid the use of parenthesis as the usage interrupts the flow of the sentence.
* Use the Oxford comma for easier parsing. Use a semi-colon in a list where the things you are listing are long.  (legacy: Rahul Pandita)
* Be gender neutral. (legacy: Rahul Pandita)
* Always remember you cannot write a scientific paper in the same manner you talk; because it is scientific writing, each word you write matters. (legacy: Akond Rahman)
* Take content out that could make a reviewer easily reject your paper.
* Have a **complete** draft to Dr. Williams a few days before your assigned reading group and especially before the conference deadline.


## Making your Paper Shorter
When you have exceeded the page limit start removing using these criteria
* Remove things that are not critical to the paper.
* Look for paragraphs that have one word on the last line and try to delete that word or some other word. Remove from sections that exceed the length guidelines (e.g. Intro is longer than 1 page and some, Related Work goes beyond page three, etc.).
* Eliminate non-essential references.
* Abbreviate in the references (e.g. FSE, TSE, "Proceedings" vs "Proc"), possibly drop location of the conferenc, don't include words like "18th Conference of ...".


## Formatting
* Formatting will be different for each publication, so find and follow the formatting guidelines.
* Sometimes captions go above tables and below figures (Table Above/Figure Below) and sometimes its reversed.
* Always number figures, tables, and equations. The numbering is different for each element, so Table 1 and Figure 1 can both appear.
* Tables/Figures must appear in the paper in the order in which they are referenced in the text. The text that says "see Table/Figure x" must appear in the text before the figure/table appears.
* Tables/Figures should appear within one page of their first reference in the text.
* Tables/Figures should be understandable in grayscale or black & white. You can not use color in submitted papers.
* If you cite an open source software system, include the seminal publication describing the software if available. Additionally, provide a footnote which points to a download URL.
* Avoid having one or two lines of a section appearing at the bottom of a column--just move the beginning of this section to the next column. A section/subsection header cannot appear at the end of a page or column. You'd need to move that to the next column/page.
* Tables should not be split across columns or pages (but may span two columns to make the Table/Figure more readable).