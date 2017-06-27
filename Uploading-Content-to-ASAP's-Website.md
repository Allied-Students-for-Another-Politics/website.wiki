# Uploading Content to ASAP's Website

This guide explains how to add a new page, post, or some other form of content to Allied Students for Another Politics' website. It's assumed that you have already written the file that you want to add to the site, so this guide will focus on using GitHub to include your file in [our repository](https://github.com/Allied-Students-for-Another-Politics/website).

## Background Information

This document will probably make the most sense if you have a basic understanding of how our website is hosted. Reading this section is not required if you want to skip to the Instructions, but it is recommended.

### "Git", "GitHub", and "GitHub Pages"

Although hosting a website usually costs money, our site is hosted with a free service called GitHub Pages, offered by [GitHub](https://github.com/). GitHub is a website for hosting [open-source](https://en.wikipedia.org/wiki/Open-source_model) projects; as the name implies, it's specifically meant for hosting [git](https://git-scm.com/) repositories (sometimes referred to as "repos"). 

Git is a version control system: a tool that makes collaborating on projects easier by allowing people to "commit" changes, view a history of the changes made, see who made which changes (and why), automatically combine changes made to the same file, etc. Git is most commonly used for managing code for software projects, but it also has many other applications.

Consider watching [this five-minute video](https://git-scm.com/video/what-is-version-control) that explains what version control does and why it's useful.

"Git" and "GitHub" can be easily confused, but they are different things! Git is the name of an open-source version control tool, whereas GitHub is a service that hosts git repositories. Git does not *have* to be used with GitHub, in fact it can be used without any git repository hosts at all. However, we are using GitHub primarily because of a free service that GitHub offers called [GitHub Pages](https://help.github.com/articles/what-is-github-pages/).

GitHub Pages essentially allows us to store our website's code in a git repository, and then it hosts a website from those files. It's important to note that the live website is always a reflection of the content stored in our git repository on GitHub. If you update something on GitHub, those changes will immediately take effect on the website.

Learning how to use the git tool itself is outside the scope of this guide (although it is worth learning); instead, you will be working with GitHub's web interface, which is easier to pick up on for those lacking experience with git. GitHub's website does manage our repository using the git tool behind the scenes, so in a sense you are using git indirectly.

## Instructions

If this is your first time contributing to our website, follow the next section; if not, skip ahead to "Uploading a File".

### Your First Time Contributing: Join our GitHub Organization

0. If you do not already have a GitHub account, register at https://github.com/join
1. Contact an ASAP member belonging to the Website ASC, provide them your GitHub username, and ask them to add you to our [GitHub organization](https://github.com/Allied-Students-for-Another-Politics). If you do not know who to ask, emailing asap-github@riseup.net should get you in touch with someone who can help.
2. Wait for an invitation to join the organization (you'll probably get an email).
3. Accept the invitation. If everything worked, you should see yourself listed [here](https://github.com/orgs/Allied-Students-for-Another-Politics/people).

###  Uploading a File

0. Go to our website's repository: https://github.com/Allied-Students-for-Another-Politics/website
1. There is a list of folders and files in the center of the page. Navigate to the folder you want to upload your file into. The folder you want to choose depends on what you're adding to the website:
   * **Announcement Post:** website/_posts/
   * **Event Post:** website/_events/
   * **Page:** website/
2. Click on the **Upload files** button.
3. Choose the file you want to add to the website.
4. In the **Commit Changes** form, write a very brief explanation of what you're adding. If you feel inclined to go into detail, you may elaborate in the bigger field.

**Please do not commit directly to the master branch!**

A git repository can have multiple branches, which are kind of like different versions of the project that diverge from a shared history. The master branch corresponds to the live site, so we don't want to change it immediately. We will commit to our own branch, and then open a "pull request"; this will allow other people to review your changes before they are "pulled" into the master branch.

5. Tick the radio button that will create a new branch for this commit and start a pull request. 
6. Choose a short and descriptive branch name (i.e. "left-bloc-event").
7. Click the **Commit changes** button. Your new branch will be created, and you will be redirected.
8. Give your pull request a title, and (optionally) write a description.
9. Review your changes below. If you're satisfied, click on the **Create pull request** button.
10. Notify someone else in the Website ASC that a pull request is open and ready for review.
11. Pat yourself on the back. You're done!# 