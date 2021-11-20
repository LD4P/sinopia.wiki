This page includes a release checklist for the Sinopia Product Owner plus documentation on ongoing Product Owner responsibilities.

# Sprint-end and release tasks
1. Review new features and bug fixes for this sprint/release. Ways to keep track of what to review:
   * As it happens, by watching tickets as they are completed during the sprint. (To see if a PR has been deployed to DEV: https://app.circleci.com/pipelines/github/LD4P/sinopia_editor)
   * Review issues / pull requests completed since previous sprint/release
   * Via Github or Zenhub look for latest closed tickets
   * In Github, to search closed issues updated after a certain date, use a query like: is:issue is:closed sort:updated-desc updated:>=2020-09-15
2. Test new features and verify fixes
   * Identify what to test. Ideally do this during sprint, or use the suggested tips above.
   * Tip: use a sheet like this to track tests when there are a lot: https://docs.google.com/spreadsheets/d/1A_RiSJDTF40i_SdZNcYivED2G93iuh97fH-ex0e0gnc/
   * Identify good examples to show in a demo while reviewing and testing features and fixes.
   * Report any bugs found.
3. Write text for home page with release highlights. Tech lead will ask for home page text when completing release checklist. Or PO can do PR for this file: https://github.com/LD4P/sinopia_editor/blob/main/src/components/home/NewsItem.jsx
4. Write release notes for this [wiki page](https://github.com/LD4P/sinopia/wiki/Latest-Release,-What's-Next) including known issues. Move older release notes to the [earlier releases page](https://github.com/LD4P/sinopia/wiki/Earlier-release-notes).
5. Plan demo. It's helpful to write a demo script.
6. Record demo using Zoom or other screen capture tool.
7. Publish demo video to [Sinopia playlist on Stanford YouTube channel](https://www.youtube.com/playlist?list=PLrOZtzLTYPJcBux29ezxZju9FgcifJ2pn). Add demo video link to release notes page.
8. Tell users about the release and invite feedback, on #sinopia Slack channel (LD4 Workspace) and user email list (sinopia-users Google group).
9. When appropriate (Work Cycle end for example) send summary to internal groups.

# Product Owner ongoing responsibilities
* Manage users and groups: respond to request from users to be added to a group in order to have edit permission; add new groups and assign users to those groups upon request
* Keep the Help menu in the Sinopia application up to date. To edit the menu, edit this page https://github.com/LD4P/sinopia/edit/master/help_and_resources/menu_content.html and submit pull request.
* With technical lead, manage the product backlog, including creating epics and prioritizing tickets. We are using ZenHub, and the current board is: https://app.zenhub.com/workspaces/sinopia-fall-2021-61099a83af54cc000f437879/
* Facilitate the [Sinopia User Group](https://docs.google.com/document/d/1-veUbkfJ-1YUfeXv5E6efBSY7iucyajamLl239MCnPo/), or act as resource for the facilitator.
* Send welcome email to new users. (Notification of user registrations comes to PO email; check if user is newly registered or just resetting password; send welcome if new.)
* Monitor Sinopia communication channels and answer questions.
  * sinopia_admin@stanford.edu email (This is a shared Stanford email and the recipients are managed via Stanford's account management page)
  * #sinopia channel in [LD4 Slack workspace](ld4.slack.com)
  * sinopia-users@googlegroups.com mailing list
* Generate Sinopia usage statistics. Estimated number of users is visible on AWS Cognito: load all users onto the screen, copy and paste into Excel for analysis. Also some better metrics are in progress in late fall 2021 work cycle