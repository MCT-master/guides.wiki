**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**

## Step 0 - Cloning the mct-master.github.io repository

This step is necessary only the the first time you use the blog, or when you use a different computer, or if you have previously deleted yout local copy of the repository.

1. Open GitHub Desktop, under Preferences -> Accounts click on Sign In and enter your GitHub.com credentials.

**NOTEALEKSANDER** include here, one of more screenshots for this sub-step **NOTEALEKSANDER**

2. In GitHub Desktop, select File -> Clone Repository... and select MCT-master/mct-master.github.io from the GitHub.com tab (you should find it there if you completed correctly step 0.1 and the Prerequisites). In the same dialog window, select the Local Path (i.e. in which local folder you want to store the a copy of the repository). 
   - Alternatively, you can enter the URL https://github.com/MCT-master/mct-master.github.io.git. Another method is to open the [mct-master.github.io repository](https://github.com/MCT-master/mct-master.github.io) in the browser, click on the green button Code, and select Open with GitHub Desktop.
   - Cloning the repository it will take some time. If your computer displays hidden files and folders, you should never manually edit or move the hidden subfolder .git (this contains the history of the repository, and it may have a significant size).

**NOTEALEKSANDER** include here, one of more screenshots for this sub-step **NOTEALEKSANDER**


## Step 1 - Adding a new post file

1. Update your local repository by selecting the mct-master.github.io in the top-left menu of GitHub Dedktop and then click on the Fetch Origin (or select Repository -> Pull).
   - It is a very good practice to update your local repository before you start working on it.

**NOTEALEKSANDER** include here, one of more screenshots for this sub-step **NOTEALEKSANDER**

2. Open the repository in Atom selecting File -> Open... and select the folder mct-master.github.io in the dialog window (this should be in the Local Path you selected in step 0.2).
   - Alternatively from GitHub, after selecting the mct-master.github.io in the top-left menu you can click on the Open in Atom button (or select Repository -> Open in Atom).

**NOTEALEKSANDER** include here, one of more screenshots for this sub-step **NOTEALEKSANDER**

3. In the Project panel of Atom, right click on the folder _*_post_drafts* and select New File (alternatively left click on folder and select File -> New File). The file must be named `YYYY-MM-DD-short-version-of-title.md` where YYYY is the year of the post, MM is the month of the post, and DD the day of the post, *.md* represents the Markdown file extension. MM and DD should always be two digits (i.e. do not use 2020-1-1-title.md for the first of January 2020, but 2020-01-01-title.md). The *short-version-of-title* must not contain spaces (use hyphens), because this name determines the URL of your blog post, i.e. https://mct-master.github.io/category/YYYY/MM/DD/short-version-of-title.html (more on category later). If you named the file properly, this will appear in the Project panel in green color.
   - files with names not aligned with the format described above will not be saved in the repository and associated posts will not be visible in the blog.
   - Atom is able to understand the content of a GitHub repository and in the Project panel files and folders are color coded accordingly:
      - Light gray - local copy identical to the repository
      - Dark gray - ignored, i.e. will not be considered when committing changes
      - Green - new, i.e. will be added to the repository when pushing the committed changes
      - Orange - modified, i.e. repository will be updated when pushing the committed changes

**NOTEALEKSANDER** include here, one of more screenshots for this sub-step **NOTEALEKSANDER**


## Step 2 - Including the frontmatter

The `YYYY-MM-DD-short-version-of-title.md` file you created in Step 1 is nothing more than a plain text file you can edit and save in Atom. The top part of the text file must include the frontmatter. The frontmatter includes important information related to your blog post. This is not visualized in the the markdown preview, but these information are used when the associated webpage and list of blog post are automatically generated. In the frontmatter, you should include all the field as in the following template.

```markdown
---
layout: post
title: "Title of the blog post"
date: YYYY-MM-DD HH:MM:SS Z
categories: category-name
author: Name1 Surname1, Name2 Surname2 
image: /assets/image/featured_image.jpg 
keywords: comma, separated, list, of, keywords
excerpt: "A short summary, typically copy-pasting the first paragraph of the blog post."
---
```

- layout:
- title:
- date:
- categories: 
   - applied-project
   - audio-programming
   - digital-audio
   - entrepreneurship
   - human-computer-interaction
   - interactive-music-systems
   - machine-learning
   - masters-thesis
   - miscellaneous
   - music-cognition
   - motion-tracking
   - other
   - people
   - physical-computing
   - portal
   - research-methods
   - scientific-computing
   - sonification
   - spatial-audio
- author: https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog-%E2%80%90-Author's-Page
- image:
- keywords:
- excerpt:

Comma, double quotes, direction slashed, space, comma separated.

+0200
/assets/image/date_username_name_of_file.jpg OR https://drive.google.com/uc?export=view&amp;id=G_DRIVE_FILENAME


check previous posts

everything you did so far exist only on local machine

Do not add or delete any volder file, unless what is specified in next guide.

all these concepts, look at blog posts in browser and the 


teletype

workflow

skip steps (draft)

(workflow with branch the repo and then merge??)

Edit a post


**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**