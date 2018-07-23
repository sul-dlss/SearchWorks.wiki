Documentation of useful steps for creating a release (WIP)

* Make sure that CHANGELOG.md is updated to reflect the new release
* Once master contains the to be released software with an updated changelog, create the release + tag in GitHub (add some basic release notes there that point to changelog)
* Coordinate w/ product team about about deployment
  * Primarily, touch base with Stu to answer: 
    * any outages?
    * any risks?
    * any new user-facing impacts?
  * The answers to the above will change the engagement. For the case of no outages, low risks, and no user-facing impacts, a follow-up email by Stu or PO to searchworks-notify@lists.stanford.edu 
* Deploy to stage.. check deploy.
* Deploy to prod.. check deploy