# Templates

This document is a child Markdown file for ``SKILL.md``, which requires a comment list and a recommendation when called. A string or ``null`` will be returned. 

The executing AI agent should check whether the academic venue is in the academic journals and conferences listed below in order of priority. 
If it is, go to the corresponding guideline. 
If it is not, check whether the academic publisher is in the academic publishers listed below. 
If it is, go to the corresponding guideline. 
Otherwise, return ``null`` to ``SKILL.md``. 

- Academic journals
  - Engineering Applications of Artificial Intelligence (EAAI)
  - Soft Computing (SOCO)
- Academic conferences
- Academic publishers
  - Frontiers
  - MDPI
  - Springer

The current version is "3.5.0+20261217.220000.000000000". 

## A. Academic journals

### Engineering Applications of Artificial Intelligence (EAAI)

Initialize the string with the following value in the fence code block. 

```text
REFEREE REPORT FORM (Strictly Confidential)

Please mark the appropriate space by typing an 'X' or N/A (not appropriate).

1. Scope
__Of general relevance
__Very relevant in the field of.......................
__Very specialized

2. Information contained
__New techniques/theory
__New application of known concepts
__Valuable confirmation of known techniques
__Repetition of known material
__Too theoretical

3. Conclusions drawn
__Adequate
__Not justified
__Suffer from major omissions
__Suffer from loose generalizations

4. Title
__Adequately descriptive
__Should be changed

5. Abstract
__Clear and adequate
__Should be rewritten
__Missing

6. Language
__Grammatically good
__Needs revision

7. Presentation and style
__Adequate
__Too brief for clarity
__Too comprehensive, must be shortened
__Contains irrelevant material
__Arrangement unsuitable; Could be better subdivided

8. Illustrations
__Number and quality adequate
__Fig(s) ...... may be omitted
__A figure is desirable to illustrate
..................................................
__Quality of prints/drawings inadequate

9 Tables
__Adequate
__Should be rearranged to represent data more clearly
__Table ...... may be omitted

10 Abbreviations, formulae, units
__Conform to acceptable norms
__Do not conform to accepted standards; should be changed
__Should be explained

11 Literature references
__Adequate
__Inadequate
__.................. cannot be located

12 The paper is graded as
__Excellent
__Good
__Acceptable
__Sound, but dull
__Confirmatory
__Without obvious significance
__Weak
__Too speculative
__Too preliminary
__Outside this journal's scope

**********************************

Please enter here any further information that is necessary before a decision can be made: 

The below checklist covers the points made in the above review form, as well as other aspects which would need to be considered when making your assessment.

1. Scope
Is there an immediate "appeal" to a practicing industrial engineer? 
Is the title explicit, attractive, and interesting? 
Is the abstract clear and to the point, stressing both the specific application and the generic aspects of the work? 

2.
Does the Introduction clearly state the application area? 

3.
Is there real evidence of the practical industrial benefits of the technologies/methodologies introduced (e.g., where it was applied, and what improvements resulted)? 
Does the Conclusion state these clearly? 

4.
Are there generic aspects that make the work applicable beyond a narrow range of applications? 
Are these clearly brought out in the paper? 

5.
Is the paper correct technically? 

6.
Is there some aspect, either in theory or application, which is new or innovative? 

7.
Is the paper intelligible, but non-trivial, to a practicing professional engineer in the field of intended application? 

8. Is the paper intelligible, and of some relevance, to practicing professional engineers in other fields? 

9.
Is the paper easy to read, i.e
* Is it to the point? 
* Is it grammatically and semantically simple and correct? 
* Are the figures, graphs, etc., clear, explicit, and properly labeled? 
* Is the mathematics essential? (Enough detail should be given so that numerical examples can be reproduced exactly, but mathematical proofs should be referenced, rather than spelled out in tedious detail.) 
* Are the references complete, and relatively easy to obtain? 
* Is the length appropriate? (Most papers will tend to be between 5 and 8 pages in length, but shorter or longer papers are acceptable if their lengths are appropriate to their contents.) 

10.
Survey/review papers should be authoritative and of high quality. 

11.
Finally,
Would the paper justify the time spent by a busy person in reading it? 
Did you, the reviewer, learn something from it? 
```

Before ``**********************************``, answer each question by replacing the ``__`` before the correct option with ``X `` according to the comment list. 
Ensure that there is a space character after the letter ``X``. Each question occupies exactly one order number. 

In contrast, after ``**********************************``, there can be one or more questions under each order number. 
Normally, answer ``N/A`` after ``Please enter here any further information that is necessary before a decision can be made: ``. 
Ensure that there is a space character between the colon at the end of the original line and the answer ``N/A``. 

Except for the questions under the order numbers 6 and 10, for each question, answer ``Yes`` or ``No`` according to the comment list. 
Ensure that there is a space character between the question mark at the end of the original line and the answer ``Yes`` or ``No``. 

For the question under Number 6, answer ``Both``, ``Only the theory``, ``Only the application``, or ``Neither`` according to the comment list. 
Ensure that there is a space character between the question mark at the end of the original line and the answer. 

For the question under the order number 10, if the target academic manuscript is not a review, answer ``N/A``. 
Otherwise, answer ``Yes`` or ``No`` according to the comment list. 
Ensure that there is a space character between the period at the end of the original line and the answer. 

Return the string to ``SKILL.md``. 

### Soft Computing (SOCO)

Initialize the string with the following value in the fence code block. 

```text
Please evaluate the manuscript according to the following criteria:

1. What are the topic and the main results of the academic manuscript? 

[Answer 1]

2. Is the topic within the scope of Soft Computing? 

[Answer 2]

3. Does the article contain sufficient new material to merit publication? 

[Answer 3]

4. Does the paper contain the proper references to existing literature? 

[Answer 4]

5. Are the abstract and the introduction understandable on their own? Do they contain the relevant facts? 

[Answer 5]

6. Is the presentation sufficiently concise and organized? Is the discussion relevant, clearly presented, and concise? 

[Answer 6]

7. Are the proofs correct? 

[Answer 7]

8. Are the experimental methods described clearly and with sufficient detail? 

[Answer 8]

9. Are the authors' conclusions justified by the data? Is the statistical treatment of the data adequate? Are the data understandable? 

[Answer 9]

10. Are there any hidden pitfalls in the experimental design that may have led the authors to erroneous conclusions? 

[Answer 10]

Free comments: 

[Answer 11]
```

Replace the placeholder ``[Answer 1]`` with a brief summary of the academic manuscript containing only printable ASCII characters. 

Replace the placeholder ``[Answer 11]`` with the content under ``Review completed`` in ``README.md``. 
If the recommendation is "Reject", remove the line that expresses willingness to review the future versions of the target academic manuscript. 
If both the absolute and relative peer-review rounds are not smaller than 2, replace ``Thank you for`` with ``Thank you again for``. 

Replace the remaining placeholders according to the comment list by answering each corresponding question in the following form. 

- For a question beginning with "Is", answer ``Yes, it is. `` or ``No, it is not. ``. 
- For a question beginning with "Does", answer ``Yes, it does. `` or ``No, it does not. ``. 
- For a question beginning with "Are" and having a plural subject, answer ``Yes, they are. `` or ``No, they are not. ``. 
- For a question beginning with "Do", answer ``Yes, they do. `` or ``No, they do not. ``. 
- For a question beginning with "Are there", answer ``Yes, there are. `` or ``No, there are not. ``. 

Only when necessary, and only if neither of those two answers applies, answer with a complete sentence containing only printable ASCII characters. 

Return the string to ``SKILL.md``. 

## B. Academic conferences

## C. Academic publishers

### Frontiers

Initialize the string with the following value in the fenced code block. 

```text
a. Is the quality of the figures and tables satisfactory? 
b. Does the reference list cover the relevant literature adequately and in an unbiased manner? 
c. Are the statistical methods valid and correctly applied (e.g., sample size, choice of test)? 
d. Is a statistician required to evaluate this study? 
e. Are the methods sufficiently documented to allow replication studies? 
Rigor: 
Quality of the writing: 
Overall quality of the content: 
Interest to a general audience: 
```

For Questions a and c, answer ``Yes``, ``No``, or ``Not Applicable`` according to the comment list. 
For Questions b, d, and e, answer ``Yes`` or ``No`` according to the comment list. 
For the remaining questions, answer 1, 2, 3, 4, or 5. The higher the value is, the higher the quality is in that aspect. 
Ensure that there is a space character between the question mark or the colon at the end of the original line and the answer. 

If the recommendation is "Reject", initialize the rejection string with the following value in the fence code block. 

```text
Reason for recommending rejection: 
Brief notes to editors: 
Brief notes to authors: 
```

Regarding ``Reason: ``, select one from the following according to the comment list. If ``Other`` is selected, no need to provide statements for ``Other``. Ensure that there is a space character after the period at the end of the sentence. 

- The manuscript contains fundamental errors that cannot be rectified through author revisions. 
- There are serious concerns about ethical issues in the manuscript that cannot be rectified through author revisions. 
- The authors are unwilling or unable to address my concerns sufficiently to make this manuscript suitable for publication. 
- Other. 

Regarding ``Brief notes to editors: ``, write a brief note in 30 words to state the core reason why the target academic manuscript should be rejected. 
Regarding ``Brief notes to authors: ``, write a brief note in 20 words that allows the authors to most significantly improve the quality of their writing. 
Ensure that there is a space character between the colon at the end of the original line and the answer. 

Otherwise, initialize the rejection string as an empty string. 

Append the rejection string to the string. Return the string to ``SKILL.md``. 

### MDPI

Initialize the string with the following value in the fenced code block. 

```text
Does the introduction provide sufficient background and include all relevant references? 
Is the research design appropriate? 
Are the methods adequately described? 
Are the results clearly presented? 
Are the conclusions supported by the results? 
Are all figures and tables clear and well-presented? 
Quality of English Language: 

Do you have any potential conflicts of interest with regard to this paper? 
Did you detect plagiarism? 	
Did you detect inappropriate self-citations by authors? 	
Do you have any other ethical concerns about this study? 

Originality/Novelty: 
Significance of Content: 
Quality of Presentation: 
Scientific Soundness: 
Interest to Readers: 
Overall Merit: 
Are the references cited in this manuscript appropriate and relevant to this research? 
```

For the first 6 questions, answer ``Yes``, ``Can be improved``, ``Must be improved``, or ``Not applicable`` according to the comment list. 
Ensure that there is a space character between the question mark at the end of the original line and the answer. 

For ``Quality of English Language: ``, answer either of the following two according to the comment list. 
Ensure that there is a space character between the colon at the end of the original line and the answer. 

- The English could be improved to more clearly express the research. 
- The English is fine and does not require any improvement. 

If the former is selected, insert ``Comments on the Quality of English Language: `` with an answer containing only printable ASCII characters on a new line right after the ``Quality of English Language: ``. 
Ensure that there is a space character between the colon at the end of the original line and the answer. 

For the middle four questions, answer ``Yes`` or ``No``. For the first question among the four, the answer is normally ``No``. 
Ensure that there is a space character between the question mark at the end of the original line and the answer. 

For the first six lines among the last seven lines, answer ``High``, ``Average``, ``Low``, or ``No Answer`` according to the comment list. Normally, ``No Answer`` should not be selected. 
Ensure that there is a space character between the colon at the end of the original line and the answer. 

Answer ``Yes`` or ``No`` to the last question according to the comment list. 
Ensure that there is a space character between the question mark at the end of the original line and the answer. 
If the answer is ``No``, insert ``Comments: `` with an answer containing only printable ASCII characters on a new line immediately after the last question. 
Ensure that there is a space character between the colon at the end of the original line and the answer. 

Return the string to ``SKILL.md``. 

### Springer

Initialize the string. When answering a question, append a stand-alone line containing the question and the answer to the string. 
Ensure that there is a space character between the question mark or the colon at the end of the original line and the answer. 

Select one of the three options to answer the first question. 

```text
* Is the study design appropriate to answer the research question (including the use of appropriate controls), and are the conclusions supported by the evidence presented? 
```

- Yes
- No, but these points can be addressed with revisions
- No, and there are fundamental issues that cannot be addressed

If the answer is not ``Yes``, answer ``Further comments: `` with printable ASCII characters only. 

Select one of the three options to answer the second question. 

```text
* Are the methods sufficiently described to allow the study to be repeated? 
```

- Yes
- No, but these points can be addressed with revisions
- No, and there are fundamental issues that cannot be addressed

If the answer is not ``Yes``, answer ``Further comments: `` with printable ASCII characters only. 

Select one of the four options to answer the third question. 

```text
* Is the use of statistics and treatment of uncertainties appropriate? 
```

- Yes
- No
- I am not able to assess this
- Not relevant to this manuscript

If the answer is not ``Yes``, answer ``Further comments: `` with printable ASCII characters only. 

Select one of the four options to answer the fourth question. 

```text
* Has guidance been provided on how overstated claims should be rewritten? 
```

- Yes, I have suggested how the text can be rewritten
- I have highlighted which claims are inaccurate
- No, I have not
- This was not needed

If the answer is not ``Yes, I have suggested how the text can be rewritten``, answer ``Further comments: `` with printable ASCII characters only. 

Select one of the three options to answer the fifth question. 

```text
* Is the presentation of the work clear? 
```

- Yes
- No, it's not suitable for publication unless extensively edited
- No, it needs some language corrections before being published

If the answer is not ``Yes``, answer ``Further comments: `` with printable ASCII characters only. 

Select one of the four options to answer the sixth question. 

```text
* Are the images in this manuscript (including electrophoretic gels and blots) free from apparent manipulation? 
```

- Yes
- No
- Not applicable
- I am not able to assess this

If the answer is not ``Yes``, answer ``Further comments: `` with printable ASCII characters only. 

Return the string to ``SKILL.md``. 
