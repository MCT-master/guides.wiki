**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**

The MCT Blog is based on [Github Pages](https://pages.github.com/). GitHub Pages is a static web hosting service offered by GitHub for hosting blogs or project documentation. All GitHub Pages content are stored in Git repository, either as files served to visitors verbatim or in Markdown format. GitHub is seamlessly integrated with [Jekyll](https://jekyllrb.com/) static web site and blog generator and [GitHub continuous integration](https://github.com/marketplace/category/continuous-integration) pipelines (not used). Each time the content source is updated, Jekyll regenerates the blog and automatically serves it via GitHub Pages infrastructure.

Using a blog based on Github Pages allows for both ease of use and for advanced web development through a variety of languages in individual posts as well as for the organization of the entire blog. By using the MCT Blog you will get familiar with a several of professionally-relevant tools.

When developing the blog locally on your computer, it is important to match the [dependencies and versions](https://pages.github.com/versions/) used in GitHub Pages, which are usually older but more stable released of Jekyll plugins and themes. For instance, if you plan to develop a new functionality for the blog that is based on a specific Jekyll plugin, you need to ensure that the same version of the plugin is available in the GitHub Pages infrastructure. 

All configuration options of the MCT Blog are specified in the _config.yml file in the in the root folder of the repository. In particular, the blog uses the *minima* theme.  The file `/assets/main.scss` includes presentation and style options that override the defaults in the minima theme. Also, the file '/_includes/social.html' has been included in the blog repository to override the default one (Youtube channels was not supported). The files '/_includes/site-search.html', '/utils/search.json', and '/utils/fetch.js' have been added to implement the blog search function.

The current version of minima used in GitHub Pages is 2.5.1 which source code is available [here](https://github.com/jekyll/minima/releases/tag/v2.5.1). The source code is automatically imported when building the blog using Jekyll (both locally and on GitHub pages servers), there is no need to download it or include it anywhere. However, at times it may be useful to inspect the source code of the theme (especially the contents of the `_sass` folder) in order to understand how to better implement certain changes or improvements. 


file size, wrong name, wrong posts, drafts, etc....



experiment fork





.gitignore

Open an issue, take the lead in solving it.
https://github.com/MCT-master/mct-master.github.io/issues

(workflow with branch the repo and then merge??)
https://www.youtube.com/watch?v=s0qk9qutycg
https://learn-the-web.algonquindesign.ca/topics/branching-github-flow/

###Maintenance

https://docs.github.com/en/github/managing-large-files/removing-files-from-a-repositorys-history

https://docs.gitlab.com/ee/user/project/repository/reducing_the_repo_size_using_git.html

https://www.zyxware.com/articles/2659/find-and-delete-files-greater-than-a-given-size-from-the-linux-command-line

https://superuser.com/questions/644272/how-do-i-delete-all-files-smaller-than-a-certain-size-in-all-subfolders

Suggestions
If you have any suggestion, request, or find major bugs, you can open an issue in the blog repository https://github.com/MCT-master/mct-master.github.io/issues and start working collaboratively on it (the code is open). When working on the code determining blog functionalities and layout, you should verify the modifications generating a local copy using Jekyll (do not push changes unless tested).


**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**
