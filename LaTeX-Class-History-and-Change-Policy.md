# History: Why does SIGPLAN have a LaTeX class?

SIGPLAN's LaTeX class was created to resolve problems introduced by
ACM in 1999, at a time of the transition from LaTeX 2.09 to LaTeX 2e.
These problems were documented in a [SIGPLAN Notices
column](http://www.cs.tufts.edu/~nr/pubs/sigplan-latex.pdf) which, for
legal reasons, is not part of the archival record in the ACM Digital
Library.
This column launched a collaborative design process that involved
dozens of SIGPLAN authors and took several
years to converge.
Most of the criteria in the original column still hold:

  - The class should make it easy for authors to create proceedings
    that look good and are relatively uniform.

  - The class exists primarily to serve the needs of readers; serving
    authors is secondary.

  - SIGPLAN cannot and should not force all authors to format their
    work in exactly the same way---the class should be flexible enough
    to enable authors to get their own pet formatting while still
    adhering to most of ACM's guidelines.

By any measure, our LaTeX class is a success: it is used by nearly all
SIGPLAN conferences, and by many other SIGs as well.

# Maintenance and continued evolution

Our LaTeX class is now in maintenance mode.
But sometimes nontrivial changes are needed.
For example, in 2013, ACM changed its copyright policies,
requiring new language in all ACM papers.
The difficulties involved in managing these changes have made it
clear that in order to manage ongoing change and evolution of our
LaTeX class, we need a documented process.

Managing the LaTeX class is part of the portfolio of SIGPLAN's
Information Director.  In order to protect our vendor from a flurry of
requests and patches from multiple sources, all requests to change our
LaTeX class should go through the Information Director or his or her
designated representative.  The Information Director is advised
by a small group of interested parties, who are chosen by the
Information Director with the advice and consent of the SIGPLAN
Executive Committee.

The Information Director and his or her advisors are guided by the following
principles, which would apply to any other longstanding API:

  - Where possible, the class file should be backward compatible, so
    authors can continue to format their old papers.

  - Proposed changes should take care not to pollute the global
    namespace of LaTeX commands.  For example, if authors need to
    choose among three options for copyright language, that choice
    should be expressed using a single command which takes an argument
    identifying the choice.

  - In a long-lived API, stability and simplicity are prime virtues.
    The Information Director and advisors should be reluctant to
    endorse changes that address localized concerns or that solve
    problems that can be solved without modifying the class file.

From time to time, program chairs may wish to change defaults or to
introduce options that primarily or exclusively serve their own
proceedings.  Such program chairs should be politely encouraged to
create "wrapper" classes "on top of" the SIGPLAN class.  Authors would
download *both* the SIGPLAN class *and* the wrapper class and would
use, e.g.,

    \documentclass[options]{pldi2014}

Such program chairs may wish to consult 
[*LaTeX 2e for Class and Package Writers*](http://latex-project.org/guides/clsguide.pdf) and to be aware of
such LaTeX commands as `\PassOptionsToClass` and `\LoadClass`.
