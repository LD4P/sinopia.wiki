# During a Development Work Cycle
1. Create work cycle "deck" to share context, goals, timeline, and priorities with project team. [Here's the latest deck](https://docs.google.com/presentation/d/1GFNXBZj-YTyxr8An-590kbieHzI8jvPoZp-I_gBR_iY/edit#slide=id.ge25c91d3b5_0_44), which serves as Sinopia project plan for the entire LD4P3 grant and includes details for each work cycle.
1. With technical lead, manage the product backlog, including creating epics and prioritizing issues. The Product Owner represents the needs of the user community when it comes to planning priorities for the work cycle. We are using ZenHub to manage issues, and the most recent board is: https://app.zenhub.com/workspaces/sinopia-fall-2021-61099a83af54cc000f437879/
   * The Product Owner has also used this [Github Project](https://github.com/orgs/LD4P/projects/5) to categorize issues by product area. This is helpful for getting an overview of what all the issues are about.
2. Test new features and bug fixes as they are deployed to the Development environment. 
   * To keep track of what to test:
     * Ideally, test things as soon as they are deployed by keeping an eye on PRs as they are merged, and issues as they are closed, via the issue board or subscribing to github notifications. (To see if a merged PR has been successfully deployed to DEV: https://app.circleci.com/pipelines/github/LD4P/sinopia_editor)
     * Sometimes you'll want to review all issues / PRs completed since a given date. In Github, to search closed issues updated after a certain date, use a query like: is:issue is:closed sort:updated-desc updated:>=2020-09-15
   * You may want to use a sheet like this to track tests and results: https://docs.google.com/spreadsheets/d/1A_RiSJDTF40i_SdZNcYivED2G93iuh97fH-ex0e0gnc/
   * If the fix or feature passes your test, apply the "PO UAT Passed" label.  
   * Identify good examples to show in a demo while reviewing and testing features and fixes.
   * Report any bugs found.
3. Write text for home page with release highlights. Tech lead will ask for home page text when completing release checklist. Or PO can do PR for this file: https://github.com/LD4P/sinopia_editor/blob/main/src/components/home/NewsItem.jsx
4. Write release notes for this [wiki page](https://github.com/LD4P/sinopia/wiki/Latest-Release,-What's-Next) including known issues. Move older release notes to the [earlier releases page](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes).
5. Produce demo of features and fixes as often as appropriate.
   * Plan the demo. It's helpful to write a demo script.
   * Record demo using Zoom or other screen capture tool.
   * Publish demo video to [Sinopia playlist on Stanford YouTube channel](https://www.youtube.com/playlist?list=PLrOZtzLTYPJcBux29ezxZju9FgcifJ2pn). Add demo video link to release notes page.
6. Keep users informed about new releases and invite feedback, on #sinopia Slack channel (LD4 Workspace) and user email list (sinopia-users Google group).
7. When appropriate (Work Cycle end for example) send summary to internal groups.
8. Write or revise [help pages](http://help.sinopia.io) to describe new and improved features.

# Ongoing responsibilities
* Manage user permissions: respond to requests from users to be added to a group in order to have edit permission; respond to requests from users to add new groups and to assign users to those groups. 
* User and group management is currently handled by Stanford staff (https://consul.stanford.edu/display/LD4P/Sinopia+Group+and+User+Management)
* Send welcome email [suggested email text here](https://docs.google.com/document/d/1wF-73nvDONXs4b4jXW_jfGZGOV4IPTY901eTKQ_D_g0/) to new users and/or users newly added to a group. 
  * (We do not currently do this, but one could also proactively add new users to the "Other" group upon receiving Cognito email notification of new user registration (currently sent to sinopia_admin@stanford.edu). Note that a user registration notification is sent to sinopia_admin@stanford.edu when a user resets their password, and the notification looks just like a new user registration. Only by checking in Cognito to see when the user was created will you know if it's a new user or a password reset.)
* Note that the Product Owner cannot create new users; new users can only be created through the account signup page in the Sinopia application, and require email confirmation by the registrant.
* Keep the Help menu in the Sinopia application up to date. To edit the menu, edit this page https://github.com/LD4P/sinopia/edit/master/help_and_resources/menu_content.html and submit pull request.
* Monitor new issues in the repo https://github.com/LD4P/sinopia_editor/issues and escalate to first responder when there's a bug that needs fixing before the next work cycle. Respond to other bugs and feature requests as appropriate, asking for additional details, offering workarounds, prioritizing and categorizing for the next work cycle, letting the author know that the issue will be considered for the next work cycle.
* Act as resource for the facilitator of the [Sinopia User Group](https://docs.google.com/document/d/1-veUbkfJ-1YUfeXv5E6efBSY7iucyajamLl239MCnPo/).
* Monitor Sinopia communication channels and answer questions.
  * sinopia_admin@stanford.edu email (This is a shared Stanford email and the recipients are managed via Stanford's account management page)
  * #sinopia channel in [LD4 Slack workspace](ld4.slack.com)
  * sinopia-users@googlegroups.com mailing list (This is the Sinopia User group mailing list.)
* Monitor Sinopia usage statistics and create reports for project stakeholders as necessary, using the Actions / Metrics feature in Sinopia. Some earlier statistics are reported here on the [LD4P3 wiki](https://wiki.lyrasis.org/display/LD4P3/Sinopia+usage+statistics).