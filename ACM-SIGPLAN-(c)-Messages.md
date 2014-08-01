## ACM Copyright policy: Choices available to authors

In the copyright discussion at <http://www.acm.org/publications/policies/copyright_policy> (which is the same as the PDF linked by Andy below), plus the page at <http://authors.acm.org/main.html> I am finding these choices:

- Government vs non-government

For non-government works, 

- Copyright may be transferred to the ACM, which will "defend" the copyright.
- Copyright may be retained by the author, but the ACM is granted an exclusive license to publish, which also gives ACM the right but not the obligation to "defend" the work against "improper use by third parties".  (In some places this license is mistakenly labeled "nonexclusive".  We are taking <http://authors.acm.org> as definitive.)
- Copyright is held by the author, the author also retains all other rights to the work, and the author pays for perpetual open access through the Digital Library.  ACM calls this option the "author-pays" option, and says that it may be coupled with any of these three options:

    - Nonexclusive license to publish
    - Exclusive license to publish
    - Copyright transfer

We propose *not* to offer all these choices through the SIGPLAN class---anyone using the SIGPLAN class who opts for the "author-pays" model will automatically confer on ACM a *nonexclusive* license to publish, rather than any of the other choices.   This restriction should be documented in the manual, and authors who don't like it should be instructed to complain to the SIGPLAN Executive Committee.

### Consequences of choices: language in the copyright space

The ACM says

>The Publication Notice is typically preceded or followed by the following Permissions Statement that informs readers of free uses they may make without requesting permission and directing them to the appropriate place to request permission for other types of re-use:

>>Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, requires prior specific permission and/or a fee. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.

>For nonexclusive licenses, the penultimate sentence of the Permissions Statement is deleted and the last sentence is altered as follows:

>>To copy otherwise, to republish, to post on servers, or to redistribute to lists, contact the Owner/Author.

### General Questions

 * What should be done about the many legacy commands for old copyright language?*
 
These should continue to work but cause LaTeX warnings. And they are simply listed in the manual as "The following commands from prior versions of the class are retained for backward compatibility, but they are deprecated.

 * How do authors of government works specify this to the LaTeX class?*

Using the legacy options. Later, we will migrate the useful ones to the new `publicationrights` API.

 * What about the unauthorized `\exclusivelicense` and`\permissiontopublish`?

Include these old (v2.8) choices as well, but fail with a message (because the old text was wrong).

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

(Issue warnings)

 * `\ACMCanadapermission` ACM copyright; equal interest by the Crown in Right of Canada.
 * `\ACMUSpermission` ACM copyright; U.S. government has the right to publish.
 * `\authorpermission` Copyright held by author.
 * `\authorversion` This is the author’s version of a paper copyrighted by the ACM. See text for an explanation.
 * `\USpublicpermission` Authored by U.S. government employee; in public domain.
 * `\Sunpermission` Copyright held by Sun Microsystems, Inc. (Only if already in 2.7)

Include the old (v2.8) choices as well, but fail with a message (because the old text was wrong).

 * `\exclusivelicense` - Fail; suggest author wants `\publicationrights{licensed}`
 * `\permissiontopublish` - Fail; suggest author wants `\publicationrights{author-pays}`

# Text examples

## `\publicationrights{transferred}`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, requires prior specific permission and/or a fee. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.  
{Conference name, dates, location}  
Copyright (c) {YEAR} ACM {Other details (ISBN + price?)}  
`http://dx.doi.org/10.1145/`*rest-of-DOI*  


## `\publicationrights{licensed}`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, contact the Owner/Author. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.  
Copyright {YEAR} held by Owner/Author. Publication Rights Licensed to ACM  
{Conference name, dates, location}  
Copyright (c) {YEAR} ACM {Other details (ISBN + price?)}  
`http://dx.doi.org/10.1145/`*rest-of-DOI*  

##  `\publicationrights{author-pays}`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for third-party components of this work must be honored. For all other uses, contact the Owner/Author.  
{Conference name, dates, location}  
{Year} Copyright held by the Owner/Author.  
ACM ISBN/yy/mm  
`http://dx.doi.org/10.1145/`*rest-of-DOI*  

## Background Documents

The official policy is here:
    

  * https://github.com/SIGPLAN/online/blob/master/background/ACM%20Author%20Rights%20and%20Publishing%20Policy.pdf
  * http://www.acm.org/publications/policies/copyright_policy

The guidelines given to authors of accepted papers are at http://authors.acm.org


