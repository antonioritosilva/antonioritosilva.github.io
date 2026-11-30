---
title: "Reviews and Inspections"
date: 2015-12-01
---

{{< youtube QwdmnQSWm80 >}}

Reviews and inspections are used to verify the quality of descriptions by auditing their content. [Software inspection](http://en.wikipedia.org/wiki/Software_inspection) has proved to be very successful, it is reported that it can help to identify more that 60% of the errors in code(1). These techniques can be applied to any kind of description. For instance, during code inspections the reviewers verify whether the code follows the established [coding conventions](http://en.wikipedia.org/wiki/Coding_conventions), and variables and functions do not have ambiguous names. Additionally, techniques like cross-checking, which help to verify the consistency of two specifications, are frequently applied to descriptions of requirements, e.g. to verify that all the entities referred in a set of [use case](http://en.wikipedia.org/wiki/Use_case) descriptions are defined in a [domain model](http://en.wikipedia.org/wiki/Domain_model) diagram, and vice-versa.

Although the activity of review and inspection has been done by humans, current research on [static analysis](http://en.wikipedia.org/wiki/Static_program_analysis) are providing empowering automatic tools to verify the consistency of code. For instance, compilers warn about variables that are declared and not used.

For the systems that do not have a formal description of the problem the review and inspection techniques are limited to do verification.

### References

1.  Fagan, M.E., "Advances in software inspections," Software Engineering, IEEE Transactions on , vol.SE-12, no.7, pp.744,751, July 1986
2. [How to do a code review](https://google.github.io/eng-practices/review/reviewer/), Google's Engineering Practices documentation
