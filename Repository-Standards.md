The DGEC is a flexible, distributed version control software platform. Constraints exist to ensure conformance with applicable federal laws and policies. These constraints ensure the continued authorization to operate within the broader GitHub community for all DGEC users, while protecting DOI Office/Bureau information assets.

The DGEC platform makes versioned source code and associated documentation available for review, (re-)use, and contribution. DOI Office/Bureau staff recognize use of the DGEC to meet these goals takes many forms – ranging from simply viewing source code, to submitting issues, to code development.

[DOI Github Enterprise Cloud - Development Guidance](https://doimspp.sharepoint.com/sites/ocio-DOI-GitHub-Enterprise/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2Focio%2DDOI%2DGitHub%2DEnterprise%2FShared%20Documents%2FGeneral%2FRules%20of%20Behavior%2FDGEC%20Development%20Guidance%2Epdf&parent=%2Fsites%2Focio%2DDOI%2DGitHub%2DEnterprise%2FShared%20Documents%2FGeneral%2FRules%20of%20Behavior&p=true&ga=1)

## Repository Classification
Repositories within the DGEC may be classified as having one of three visibility types – private, internal, or public. Code intended for public release must be first created within a private or internal repository pending approval for release following the Office/Bureau-specific policy. Repository characteristics are:
* Repository Type: The classification of the repository.
* Visibility: The scope of access for DGEC and non-DGEC users.
* Information Type: The classifications of information that are allowable within the repository.
* Use Context: The intended use of the repository type within the DGEC.

Repository visibility may be set at one of three levels noted above depending on the information type contained within the repository. Repository maintainers are responsible for identifying and maintaining the appropriate classification for their repositories.

## Repository Ownership
Repositories within DGEC MUST be maintained by DOI Office/Bureau staff. Therefore, it is prohibited to transfer repository ownership to a non-DGEC 
organization or to create repositories solely for sponsored collaborators.

It is recognized that in some instances development efforts occur through external contracts. Source code repositories delivered through external contracts should be transferred to an appropriate DGEC organization repository upon completion of the contracted work.

Therefore, DOI Office/Bureau staff may transfer repositories into the DGEC as part of a completed contract or collaboration. The repository must be maintained by these staff within the DGEC upon taking ownership.

DGEC provides an approved system for code versioning and development of custom code for DOI Office/Bureau projects while also providing an avenue for publishing this code to code.gov and facilitating DOI’s code inventory

## Users
DGEC users are the DOI Office/Bureau staff and sponsored collaborators with write, maintain, and administrative privileges providing access to some or all repositories within the DGEC. Sponsored collaborators are external, non-DOI staff who have write or maintain privileges for repositories within the DGEC (see workflows in Sponsored collaborator documentation). 

The specific privileges available to DGEC users are available within the [Repository Roles for an Organization](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization) documentation. Please note 
that all DGEC users, including sponsored collaborators, require a licensed seat from their DOI/Bureau/Office. To obtain a licensed seat, please contact your DGEC license manager.

Training resources for all DGEC users are available in DOI Talent and for questions related to GitHub see the GitHub.com documentation. For questions or assistance, please use the [DGEC Support channel in Microsoft Teams](https://teams.microsoft.com/l/channel/19%3Af0a88d8b77184bb383fca36ba7d21bcc%40thread.tacv2/Support?groupId=d4efc622-75c1-4e59-9876-4cfa6fa3d88d&tenantId=0693b5ba-4b18-4d7b-9341-f32f400a5494).

## Data
DGEC is primarily a tool for code/software development and management, so repositories **SHOULD NOT** be used to host data that are hosted in other systems 
within DOI. Three exceptions to this prohibition are:
* Sample or example data either wholly reproduced or subset from publicly available and appropriately licensed data are allowable.
* Test data used for testing the source code in the repository either wholly reproduced or subset from publicly available and appropriately licensed data 
are allowable.
* Entirely synthetic or programmatically generated data, used as examples or for the purposes of software testing.

## Visibility
Public repositories within the DGEC are visible by anyone. Registered GitHub users can therefore use the suite of collaboration and contribution capabilities including forking projects, opening issues, engaging in discussions, and submitting pull requests. Content submitted to DGEC repositories must comply with all applicable constraints. DGEC users with write and maintain permissions must help ensure that 
acceptable use policies are followed. Users:
* **Must** ensure issues and pull requests do not include any prohibited data, PII, or sensitive information. If issues submitted by non-DGEC contributors do 
include prohibited such information, content must be moderated as quickly as is reasonably possible. 
* **Must** review all pull requests to ensure compliance with data and content standards enumerated above, all DOI/Bureau/Office requirements, and all 
center level requirements.
* **Should** [Squash and Merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#squash-and-merge-your-pull-request-commits) pull requests to reduce the overall review burden. This ensures that every commit does not need to be reviewed, only 
the head of the pull request needs to be checked.

## Naming Repos 
[From this How-To Guide on GitHub](https://github.com/bcgov/BC-Policy-Framework-For-GitHub/blob/master/BC-Gov-Org-HowTo/Naming-Repos.md)

Naming a GitHub repo seems so simple - you'd just want something that is:

- Descriptive
- Readable
- Consistent
- Contextual
- Future-friendly
- Extensible
- Reusable
- Brief (short / succinct)

Although there is no wrong way to name a repo, some names are better than others. Here are some considerations for picking an awesome name for your GitHub repo.


### Follow Conventions
Following the naming conventions that are established for a particular project, code language or community is good place to start. But often Git projects are for websites where many languages are in play. For simplicity sake, modeling website repos after the domain makes sense.

    * http://domain.com ➔ domain.com.git
    * http://sub.domain.com ➔ sub.domain.com.git

For other projects, let's keep the lowercase and dashes pattern:
* star-wars.git
*     the-empire-strikes-back.git
*     return-of-the-jedi.git

### What about CamelCase?
The problem with camel case is that there are often different interpretations of words - for example, checkinService vs checkInService. Also, it is difficult with auto-completion if you have many similarly named repos to have to constantly check if the person who created the repo you care about used a certain breakdown of the upper and lower cases. It's also best to avoid upper case, no one likes yelling.

### Be specific
You may find you have to differentiate between similar ideas later.

- Use wildlife-locator-rest-service instead of locator-service or wildlife-rest-service.
- Be consistent. 
- How do you want your repositories to be sorted/grouped?

Without favouring any particular naming choice, remember that a git repo can be cloned into any root directory of your choice:

    `git clone https://github.com/user/repo.git myDir`

Here repo.git would be cloned into the myDir directory.

So even if your naming convention for a public repo ended up to be slightly incorrect, it would still be possible to fix it on the client side.

That is why, in a distributed environment where any client can do whatever he/she wants, there isn't really a naming convention for Git repo.
(except to reserve "xxx.git" for bare form of the repo 'xxx')

