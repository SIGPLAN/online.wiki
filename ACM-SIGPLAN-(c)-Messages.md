The official policy is here:
    

  * https://github.com/SIGPLAN/online/blob/master/background/ACM%20Author%20Rights%20and%20Publishing%20Policy.pdf
  * http://www.acm.org/publications/policies/copyright_policy

The guidelines given to authors of accepted papers are at http://authors.acm.org

## Options

Three main choices:

| LaTeX Option           |  Notes
|------------------------|---------------------------------------------------------------------------------|
| `\acmcopyright`        | Copyright ACM                                                                   |
| `\nonexclusivelicense` | Copyright is held by the owner/author(s). <BR>Publication rights licensed to ACM. |
| `\openaccess`          | Copyright is held by the owner/author(s). <BR>**(Open access; no cost)**            |                             

Other legacy choices:

 * `\ACMCanadapermission` ACM copyright; equal interest by the Crown in Right of Canada.
 * `\ACMUSpermission` ACM copyright; U.S. government has the right to publish.
 * `\authorpermission` Copyright held by author.
 * `\authorversion` This is the author’s version of a paper copyrighted by the ACM. See text for an explanation.
 * `\USpublicpermission` Authored by U.S. government employee; in public domain.
 * `\Sunpermission` Copyright held by Sun Microsystems, Inc. (Only if already in 2.7)

Warning about old (v2.8) choices:

 * `\exclusivelicense` - Warn about this; suggest author wants `nonexclusivelicense`
 * `\permissiontopublish` - Wan about this; suggest author wants `openaccess`

# Text examples

## `\acmcopyright`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, requires prior specific permission and/or a fee. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.  
{Conference Details}  
Copyright (c) {YEAR} ACM {Other details (ISBN + price?)}  
`http://dx.doi.org/10.1145/`*rest-of-DOI*


## `\nonexclusivelicense`

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. Abstracting with credit is permitted. To copy otherwise, to republish, to post on servers, or to redistribute to lists, contact the Owner/Author. Request permissions from permissions@acm.org or Publications Dept., ACM, Inc., fax +1 (212) 869-0481.  
"Copyright {YEAR} held by Owner/Author. Publication Rights Licensed to ACM"  
{Conference Details}  
Copyright (c) {YEAR} ACM {Other details (ISBN + price?)}  
`http://dx.doi.org/10.1145/`*rest-of-DOI*

## `\openaccess`

**Norman - I'm not sure about this one; the 3 choices for (c) message do not line up with the 3 choices for authors (give to ACM, license to ACM, open access). I've used the v2.8 text here, which seems reasonable. The ACM document is not clear what do.**

Permission to make digital or hard copies of part or all of this work for personal or classroom use is granted without fee provided that copies are not made or distributed for profit or commercial advantage and that copies bear this notice and the full citation on the first page. Copyrights for components of this work owned by others than ACM must be honored. For all other uses, contact the owner/author(s).  
Copyright {YEAR} held by Owner/Author.  
{Conference Details}  
Copyright (c) {YEAR} ACM {Other details (ISBN + **no price**)}  
`http://dx.doi.org/10.1145/`*rest-of-DOI*

**Andy: I'm not sure if open-access papers have a DOI.**
