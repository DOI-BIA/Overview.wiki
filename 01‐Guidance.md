Welcome to the GitHub guidance wiki for Indian Affairs! This is the jump-off point for all guidance related to software development in the Bureau of Indian Affairs (BIA) where GitHub will be used as the version control system and/or for developers to collaborate.  

* The main organization page is at [https://github.com/DOI-BIA](https://github.com/DOI-BIA).
* The BIA Github Admin is Christopher (Chris) J Allen (christopherj.allen@bia.gov) with the Office of Information Technology - [chrisallen-bia](https://github.com/chrisallen-bia)
* The main GitHub Listing of DOI Department Offices repository can be found at [https://www.github.com/DOI-DO](https://github.com/DOI-DO).  

DOI Enterprise Cloud-based GitHub environment provides an approved DOI-wide collaboration platform for source code collaboration and version control. If you are currently using GitHub.com and are managing official bureau repositories, they must be migrated to this environment.

Additional Guidance for the Department of Interior Github Enterprise Cloud can be at the [DGEC Sharepoint Site](https://doimspp.sharepoint.com/sites/ocio-DOI-GitHub-Enterprise/SitePages/Home.aspx).

## Background: Why is Github needed within BIA?

In addition to previous policies on [Paperwork Elimination](https://www.whitehouse.gov/omb/fedreg_gpea2), Transparency and Open Government [M-09-12](https://www.whitehouse.gov/sites/whitehouse.gov/files/omb/memoranda/2009/m09-12.pdf) and [M-10-06](https://www.treasury.gov/open/Documents/m10-06.pdf), and [Guidance for Third Party Application Use](https://obamawhitehouse.archives.gov/sites/default/files/omb/assets/memoranda_2010/m10-23.pdf), the following more recent policies prescribe direction to be followed with regard to websites, digital services and application code:  [Policies for Federal Agency Public Websites and Digital Services M-17-06](https://www.whitehouse.gov/sites/whitehouse.gov/files/omb/memoranda/2017/m-17-06.pdf) and [Federal Source Code policy M-16-21](https://code.gov/#/policy-guide/policy/introduction).  

These prescribe that all Government websites and digital services shall be open and searchable. They also prescribe that if it is determined that custom-built software needs to be written, making the code available as open-source software (OSS) must be considered to perpetuate both transparency and Government-wide code reuse.  These policies include provisions requiring agencies to start storing new code and code inventories on [Code.gov](https://code.gov/#/).  

It is our hope that by releasing as much of BIA's source code as possible to GitHub, we can share and learn with other agencies and individuals everywhere, whether working in Government, or not.  This is consistent with the true spirit of open source software development and open government. 

Making the code open source helps government to implement cohesive code management and being better situated to deal with vendor turnover. If the code is public to the Department, federal project teams can see the code on a regular basis and check for pragmatic prose. As vendors transition, the code will be complete in one place and contract transition issues will be lessened.  

## Getting Started

Accounts in Github are free and personal. It is recommended that your account username be your BIA username followed by a hyphen, followed by lowercase "bia". For example: "syazzie-bia".

Once you have an account, associate your official BIA email address with your GitHub account. Ensure your official email address is public. Also, when taking any web-based actions on GitHub, make sure your primary email address is set to your official BIA email address (username@bia.gov or username@indianaffairs.gov).  

Once your account is created, users must implement both two-factor (2FA) authentication and use SSH Keys when using GitHub to enhance security.  
See [here](https://help.github.com/articles/securing-your-account-with-two-factor-authentication-2fa/) for how to turn on 2FA, and [Connecting to Github with SSH](https://help.github.com/articles/connecting-to-github-with-ssh/). 

## Join the BIA Organization on GitHub

Once you have a GitHub account, send an email to christopherj.allen@bia.gov and request to join the BIA organization - [https://github.com/DOI-BIA}(https://github.com/DOI-BIA).
* Include your GitHub account name
Once your organization administrator approves your membership, they will invite you to join the BIA organization. Once you have accepted the invitation, by default your account will be listed as 'Private'. 
![Screenshot of an entry in the list of organization members. Next to the username, a dropdown menu, labeled &quot;Private&quot;, is outlined in dark orange.](https://docs.github.com/assets/cb-24928/mw-1440/images/help/organizations/member-visibility-link.webp)

Realize that all usage of the DOI-BIA organization is subject to the [BIA Code of Conduct](https://github.com/DOI-BIA/01-guidance/blob/master/CODE_OF_CONDUCT.md).
  
### How does GitHub work?

Training on the use of Github is beyond the scope of this set of guidance, however, more info can be found on the [official GitHub Youtube channel -GitHub for Beginners Playlist ](https://youtube.com/playlist?list=PL0lo9MOBetEFcp4SCWinBdpml9B2U25-f&si=aaITNOk0W0Rys_en).

### Code Repository Management

It is crucial that BIA keeps their home repository/organization clean and maintained, whereby old code that is end-of-life and/or no longer used will be taken down. In these cases, the BIA Github administration team will work with the code sponsors/owners to decide whether or not code should continue to be hosted. In those cases where the code is to be removed, it shall be archived pursuant to the [official GitHub instructions to archive repositories](https://help.github.com/en/articles/archiving-repositories).  A descriptive note shall be added in the project description field at the top of the page before/while doing the archiving. 

It should also be noted that any and all code that is part of a system(s) that are considered "investments" (see Capitol Planning and Investment Control - CPIC for definitions of what constitutes an investment) shall be properly decommissioned according to those policies [Click here for BLM CPIC policies](https://sites.google.com/a/blm.gov/wo800im/policies) and [here for DOI CPIC policies] (https://www.doi.gov/ocio/policy-mgmt-support/capital-planning-and-investment-control).  All [DOI](hhttps://www.doi.gov/ocio/policy-mgmt-support/information-and-records-management/records-management-policies-guidance) and [BIA](https://doimspp.sharepoint.com/sites/ocio-eerdms/SitePages/Records%20Management%20Guidebook.aspx?ga=1&isSPOFile=1&xsdata=MDV8MDJ8fGIzODg5ZWZjM2Y4ZDRjNjU0MTQwMDhkZTZhNjhmMzMyfDA2OTNiNWJhNGIxODRkN2I5MzQxZjMyZjQwMGE1NDk0fDB8MHw2MzkwNjUxOTYxMjI0ODkxNTJ8VW5rbm93bnxWR1ZoYlhOVFpXTjFjbWwwZVZObGNuWnBZMlY4ZXlKRFFTSTZJbFJsWVcxelgwRlVVRk5sY25acFkyVmZVMUJQVEU5R0lpd2lWaUk2SWpBdU1DNHdNREF3SWl3aVVDSTZJbGRwYmpNeUlpd2lRVTRpT2lKUGRHaGxjaUlzSWxkVUlqb3hNWDA9fDF8TDJOb1lYUnpMekU1T2pBeU9UZzBNRFU1TFRCaE5tUXROREpqTnkwNU5Ua3dMVEppT1RBNE5UTmxOemM0TlY4Mk5XSmlZVGM1TXkxa1ptRTRMVFJsT1dJdFlUWmlPQzB3WldKaE5tRTNZek0wWmpWQWRXNXhMbWRpYkM1emNHRmpaWE12YldWemMyRm5aWE12TVRjM01Ea3lNamd4TURVd01nPT18MGQyZDRkZmFiMmFkNGEzMjQxNDAwOGRlNmE2OGYzMzJ8MTk3YTliNjAxYTY3NDlmNWE1MzMxMzkzMjdmNmRmMDc%3D&sdata=SERDck83VzhDOVp5TWhDR2QxdStVakMydTlZSnhtN1ZEL3kwbHA3R0ZWTT0%3D&ovuser=0693b5ba-4b18-4d7b-9341-f32f400a5494%2CChristopherJ.Allen%40indianaffairs.gov&OR=Teams-HL&CT=1776444571132&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiI0OS8yNjAyMjcwNDIxNSJ9) records management policies and procedures shall also be taken into consideration. 

### Other Guidance

[Privacy Impact Assessment](https://www.doi.gov/sites/doi.gov/files/uploads/GitHub-Adapted-PIA.pdf) - Department of Interior Adapted Privacy Impact Assessment for GitHub  
  
[Terms Of Service](https://help.github.com/articles/amendment-to-github-terms-of-service-applicable-to-u-s-federal-government-users/) - Agreement between GitHub, Inc. and U.S. federal government users 

[BIA Source Code Policy](https://www.github.com/DOI-BIA) - Based on Consumer Financial Protection Bureau (CFPB) Source Code Policy
  
[BIA GitHub Code of Conduct](https://github.com/DOI-BIA/01-guidance/blob/master/CODE_OF_CONDUCT.md) - This Code of Conduct is distributed under a Creative Commons Attribution-ShareAlike license

[Code Review Guidelines](https://github.com/DOI-BIA/01-guidance/wiki/BLM-Code-Review-Guidelines) - Based on Consumer Financial Protection Bureau (CFPB) Code Review Guidelines  

[Government Best Practices for open source using GitHub from 18f](https://www.digitalgov.gov/2013/11/06/github-for-government/)  

[Government best practices](http://government.github.io/best-practices/) - Note this is for Governmental entities of any size (national/federal, state, local, and municipal) and for any country

[Repository Naming Standards](https://github.com/DOI-BLM/01-guidance/wiki/Repository-Naming-Standards)

[Notes on GitHub and FedRamp](https://github.com/government/best-practices/issues/35) - Government account required for access