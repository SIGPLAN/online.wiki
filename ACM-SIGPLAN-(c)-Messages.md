## ACM Copyright policy

In the copyright discussion at <http://www.acm.org/publications/policies/copyright_policy> (which is the same as the PDF linked by Andy above), I am finding these choices:

- Government vs non-government

For non-government works, 

- Copyright may be held by the ACM
- Copyright may be held by the author, but the ACM is granted an (exclusive?) license to publish
- Copyright is held by the author, and the ACM is granted a non-exclusive license to publish (also called "open access")

The ACM says

>The Publication Notice is typically preceded or followed by the following Permissions Statement that informs readers of free uses they may make without requesting permission and directing them to the appropriate place to request permission for other types of re-use:

>>Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, requires prior specific permission and/or a fee. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.

>For nonexclusive licenses, the penultimate sentence of the Permissions Statement is deleted and the last sentence is altered as follows:

>>To copy otherwise, to republish, to post on servers, or to redistribute to lists, contact the Owner/Author.


## ACM information for authors

At <http://authors.acm.org/main.html>, which is different from the PDF linked by Andy above, but was sent to me by ACM "Rights Review", I am finding three choices:

- "ACM's traditional copyright transfer agreement"

- "An exclusive licensing agreement"

- "ACM's author-pays option"


## Proposal for the SIGPLAN class

We propose that the SIGPLAN LaTeX class support these three choices as follows:

    \publicationrights{transferred}
    \publicationrights{licensed}
    \publicationrights{author-pays}

The default should be `licensed`.

The DOI information might be

    \copyrightdoi{...}

And all of this info should appear in Section 3.2 of the authors' guide, whose title should be changed to **Conference and paper information and publication rights**.

Other legacy choices:

 * `\ACMCanadapermission` ACM copyright; equal interest by the Crown in Right of Canada.
 * `\ACMUSpermission` ACM copyright; U.S. government has the right to publish.
 * `\authorpermission` Copyright held by author.
 * `\authorversion` This is the author’s version of a paper copyrighted by the ACM. See text for an explanation.
 * `\USpublicpermission` Authored by U.S. government employee; in public domain.
 * `\Sunpermission` Copyright held by Sun Microsystems, Inc. (Only if already in 2.7)

Warning about old (v2.8) choices:

 * `\exclusivelicense` - Warn about this; suggest author wants `\publicationrights{licensed}`
 * `\permissiontopublish` - Wan about this; suggest author wants `\publicationrights{author-pays}`

# Text examples

## `\publicationrights{transferred}`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, requires prior specific permission and/or a fee. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.  
{Conference name, dates, location}  
Copyright (c) {YEAR} ACM {Other details (ISBN + price?)}  
DOI: `http://dx.doi.org/10.1145/`*rest-of-DOI*


## `\publicationrights{licensed}`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, contact the Owner/Author. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.  
Copyright {YEAR} held by Owner/Author. Publication Rights Licensed to ACM  
{Conference name, dates, location}  
Copyright (c) {YEAR} ACM {Other details (ISBN + price?)}  
DOI: `http://dx.doi.org/10.1145/`*rest-of-DOI*

##  `\publicationrights{author-pays}`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for third-party components of this work must be honored. For all other uses, contact the Owner/Author.  
{Conference name, dates, location}
[year] Copyright held by the Owner/Author.
ACM ISBN/yy/mm
DOI: `http://dx.doi.org/10.1145/`*rest-of-DOI*


**Norman - I'm not sure about this one; the 3 choices for (c) message do not line up with the 3 choices for authors (give to ACM, license to ACM, open access). I've used the v2.8 text here, which seems reasonable. The ACM document is not clear what do.**

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. For all other uses, contact the owner/author(s).  
Copyright {YEAR} held by Owner/Author.  
{Conference Details}  
Copyright (c) {YEAR} ACM {Other details (ISBN + **no price**)}  
`http://dx.doi.org/10.1145/`*rest-of-DOI*

**Andy: I'm not sure if open-access papers have a DOI.**

## Background Documents

The official policy is here:
    

  * https://github.com/SIGPLAN/online/blob/master/background/ACM%20Author%20Rights%20and%20Publishing%20Policy.pdf
  * http://www.acm.org/publications/policies/copyright_policy

The guidelines given to authors of accepted papers are at http://authors.acm.org


