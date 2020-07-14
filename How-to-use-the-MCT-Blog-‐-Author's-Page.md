**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**

(coming soon)

Authors Page
This is probably the biggest new feature of the blog. When you open a post, you can click on the author name, this will bring you to a page listing all works of a specific author (this won’t work on the post preview list, but it can be added with a bit more coding). These pages are also accessible from the “About” page, where you find a list of all students for each intake. The author pages are static, so you use it as your personal portfolio and send it to other (e.g. https://mct-master.github.io/authors/guysion.html ).
 
How this works:
In the repository there is a folder named _authors. This contains an .md file for each author. If you change the name of that file, the resulting URL of author page will change (i.e. changing guysion.md to sionguy.md will generate a URL ending with sionguy.html).
Inside the .md there is only one field “name: FirstName LastName”. Feel free to add anything below the “---” (text, multimedia, as you do in any other blog post). This will show before the list of your works.
The list of works of an author includes all the blog posts in which one of the names listed in the field “author: ” matches with the field “FirstName LastName”. It is very important that the list of authors is comma separated (do not use “&” or “and” for the last author). For this to work, it is also very important to be consistent with your author name. In all existing posts, your name authors have been aligned to FirstName LastName (abbreviations, middle names, initials, first name only have been removed). You are advised to be consistent in future posts if you want this to work.
In case there is a post that you do not want to show in the list, modify your name in the post to not match the one in the author.md (e.g. use initial for first name, or put a hyphen between first and last name). We may think about creating an exclusion list in the future.
 

Teams by year
The posts in which you introduce the teams has been edited as it follows: the category has been changed to “people”, the intake year has been added to the post title.
 

**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**