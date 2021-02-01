Welcome to the BAM wiki!

# BAM 1.0 

BAM 1.0 is the initial release of BAM Announcements Manager, released in 2014 to bring powerful and stable announcements to MyBB 1.6 and 1.8 forums. This release was evaluated through a three month beta cycle prior to release, allowing for a very stable initial release. BAM 1.0 remains compatible with current MyBB versions, but this version of BAM is very old and currently unmaintained. 

# BAM 2.0

**BAM 2.0 is the current stable release**

BAM 2.0 brings many new features and has been refactored from the ground up to rethink all header announcement/banner needs. Many new features have been added, including the ability to display announcements on certain pages, announcement dismissals, forum display announcements, new color styles, and many other new features. 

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

# Future Roadmap 

No major version updates are planned for MyBB 1.8.x forums. Major releases would risk creating new bugs and/or issues for existing installs, and would also break the many translations and alternative versions of BAM that have circulated on alternative international MyBB Communities. BAM 2.x is dedicated to stability and to a well-maintained 2.x branch for the lifetime of MyBB 1.8. 

## BAM 3.0+

This version will be released as a port of the current 2.x branch for MyBB 1.9 (when 1.9 is released and ready). Because MyBB 1.9's templates are heavily refactored, we will likely focus largely on stylistic changes and will create new settings to handle different themes/templates for announcements. This will allow announcements to be useful for a wide variety of banner-related needs, and will blend nicely with a plethora of new styles and themes for MyBB. 

Development has not started for this release. Development will begin when MyBB 1.9 is in beta 2+ and nearing release. 

