This is a page to track the agenda items for the next community meeting.

July 28, 2016 - 18:00 GMT
* .NET Core support
 * Would like to support .NET core for both IronPython2 and IronPython3
 * Do we want to wait for the csproj version of .NET core, or start now with xproj/project.json?
  * @slozier will look at what API's might be missing currently for .NET core support
  * We'll move to the xproj/project.json now and then use the upgrade path to csproj in the future when it is released
* Follow-up on bug triage
 * We've triaged about 150 issues and are down from 986 open issues to 906 open issues
 * If someone can't remove the untriaged label, put a comment with an @slide to remove it
* IronPython 2.7.6 releases
 * RC1 and RC2 released last week
 * Need to upload packages to NuGet
  * @slide just got permission last night, will upload today
 * @ethanhs will update ironpython.net via PR with announcements and info 
* Updating stdlib
 * Target Python 2.7.12 stdlib
 * @slide will do a compare of 2.7.12 vs what we have in LCA_RESTRICTED an see what the pain will be like
 * Would like to include update into another RC
* Next Meeting
 * August 18, 18:00 GMT