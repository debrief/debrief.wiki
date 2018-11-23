Welcome to the team.

Debrief is a desktop software application used by analysts in governments, industry, and academia around the world. They use it to replay experiments/wargames at sea involving ships, submarines and helicopters.  As with lots of domains, this domain has some specific technical language and terms.  Since the users are experts in the domain, they already understand the language - so it doesn't get explained in the software or user documentation.

But, you don't understand the technical language.  So, here's a [glossary](glossary) in case you get stuck.

## All team members
Note: you're going to familiarise yourself with Debrief.  That means you're going through an experience similar to one of my *real* users.  So, I'd like you to keep a record of what doesn't make sense, looks broken, or just didn't seem right.  Doing this means you'll be delivering value from the start!

Here are the steps to getting started in the Debrief project:
1. Have a read of the Debrief web-site: http://debrief.info/ . (if some parts of the home page look blank, please try another browser.  That's on the to-do list)
2. Watch the overview video: https://www.youtube.com/watch?v=1KC6adp75lw&list=PLP4kZJRsqOSXRNwotWG5p5uMLSnQ-NG4U
3. Watch the video on how to obtain/install Debrief: https://www.youtube.com/watch?v=uKNkxhV0ECY&list=PLP4kZJRsqOSWYubZvLg17_sq4QtRW7T16&index=1
4. Now download the software (you may need to install Java first - you're welcome to ask me, or someone else on the team for support in this)
5. Next work through the Debrief tutorial: http://debrief.info/library/DebriefNG_Tutorial.pdf

Once you've done all that, you should be able to be productive on the project.

## Zenhub Plugin

1. If you're going to be working with User Stories (issues) in this repo, then you'll probably need to add the ZenHub browser plugin - it adds some Agile/Scrum features to GitHub.  
2. You can install it from https://github.com/marketplace/zenhub. Zenhub is free for open source projects so you should be able to select free plan. 
3. Click on get the extension button.
4. Allow add in to your browser
5. You should have, by now, Zenhub tab added to your github repo.

![ZenHub button](https://user-images.githubusercontent.com/1108513/42617406-77be542a-85a9-11e8-8768-59167d516a2f.png)

## Developers
If you're going to have a developer role, then you should also follow these steps:
1. Fork the Debrief repo (_this one_) in GitHub
1. Open Eclipse Oxygen for RCP and RAP Developers
1. Create a new workspace
1. Import the app as a series of Eclipse Projects
1. Go into `org.mwc.product` project
1. Open `debrief.product`
1. Select `Launch an Eclipse application`
1. It may fail to open because some plugins are missing.  Go into the **Run Configurations** dialog, then **Plugins**, then **Add Required Plug-ins**
1. There's a `contribs` folder in the top level of the repo. In there are two settings files, they contain the `Eclipse Code Cleanup` settings, and the `Eclipse Java Format` settings.  You should import them into your Eclipse via the Preferences window.

### Keeping busy
Here’s a link.  It’s a view of Debrief issues in the `Current` milestone, that aren’t assigned to anyone:
https://github.com/debrief/debrief/issues?q=is%3Aopen+is%3Aissue+milestone%3ACurrent+no%3Aassignee

Each has an estimate (in days), in the blue circle.

If you want a new task, and it’s not convenient to talk to me, feel free to skim down through that list and pick something off that:
a) appears to suit your skill-set
b) looks interesting
c) you think you can make progress with.

Once you start an issue, please assign it to yourself.

### Pull requests
* Note: we're using a git-flow style of branching, as described [here](https://nvie.com/posts/a-successful-git-branching-model/) 
* We're going to be using Pull Requests as "tracking PRs", to allow an ongoing discussion on the code. So, please create a PR as soon as you first push your branch.  This practice also means that our friend Travis (travis-ci.org) will silently run integration tests on your new code.
* We tie Pull Requests closely to Issues. So, if the Pull Request completely satisfies an Issue, includes `Fixes #1234` in the PR description/comment field. This will then link the two entities.  Then, when the PR is closed, GitHub will also close the Issue, including an updated link to the PR.   But, if the PR doesn't completely satisfy the issue, just use `Supports #1234` in the description/comment field.  This will prevent the Issue from being closed as the PR is closed, but still links them together.  More details [here](https://blog.github.com/2013-05-14-closing-issues-via-pull-requests/)

### Project settings
* We've got a standard set of Eclipse settings for code formatting and code cleanup.  Include them in your copy of Eclipse in the `Preferences` pane by navigating to `Java > Code Style > Formatter` then importing the file from `contribs\eclipse_code_format.xml`.  
* Similarly, the `Java > Code Style > Clean Up` settings are in `contribs\code_cleanup_settings.xml`.  Before you commit new code, it's worth running  code clean up.  It will reduce the errors thrown by the Codacy static analysis tool that reviews PRs.