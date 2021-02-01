Welcome to the BAM wiki!

# BAM 2.0

**BAM 2.0 is the current stable release**

This release can be downloaded either directly from Github, or from the MyBB Community Extend website. If downloading from Github, make sure to download directly from the **releases** page to ensure that you are downloading the stable release. 

**2.1 is in staging**

This is the next maintenance/bug fix release. You may track progress in the **issues** section of this repository, or alternatively report bugs/request fixes/changes of your own. 

**Changes in 2.1**

* Fix bug causing certain HTML tags or MyCodes to display below the announcement (Lists, divs, align tags, etc)
* Fix mouse on hover for dismiss button. (Now properly shows pointer)
* Add unofficial [@forum] tag to optionally disable forum display on new reply/newthread pages. (Overrides other display settings. Added by request, undocumented feature) 
* Fix SQL error on newmember tag on certain MyBB installations with nonstandard DB prefix. 
* Adjust alignment of ACP icons. 
* Allow **MyBB Core** URLs to (mostly) work with Google SEO. (You must copy/paste the standard URLs into the announcement, NOT the Google SEO rewrites. However, an internal change has been made to enable this to work.)

**Template Changes:** 1 (bam_announcement)

**Language File Changes:** None. All existing 2.0+ language packs will be fully compatible with BAM 2.1. 