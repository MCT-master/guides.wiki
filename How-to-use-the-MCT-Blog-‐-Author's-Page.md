**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**

## Create your own page

If you open any post on the MCT Blog you will notice that is possible to click on most author's name. This will lead you to a page that includes all works produced by the specific author. It is possible to access the same page clicking on the name listed in the [people](https://mct-master.github.io/about/) page, which are organized by intake and by affiliated institution. The author pages are static and can be accessed by a unique URL. You can use your author's page as your personal MCT portfolio (they will not be deleted after graduation).

We integrated in the MCT Blog code that identifies unique authors and consolidate the work they produced in a list of posts (accessible via hyperlink). However, the author page will not appear automatically as soon as you create a post with your name. The author page has to be created manually following these steps.

1. Open the blog repository in Atom selecting File -> Open... and select the folder mct-master.github.io in the dialog window.

2. In the Project panel right click on the folder `_authors` and select New File. The file should be named as your first name followed by your last name .md (no spaces, no hyphens, no capital letters) such as `firstnamelastname.md`. This will generate your author page at the address `https://mct-master.github.io/authors/firstnamelastname.html`.

3. Add the following text to the file
   ```
   ---
   name: FirstName LastName
   ---
   ```
   In the repository there is a folder named _authors. This contains an .md file for each author. If you change the name of that file, the resulting URL of author page will change (i.e. changing guysion.md to sionguy.md will generate a URL ending with sionguy.html).
Inside the .md there is only one field “name: FirstName LastName”. The list of works of an author includes all the blog posts in which one of the names listed in the field “author: ” matches with the field “FirstName LastName”. It is very important that the list of authors is comma separated (do not use “&” or “and” for the last author). For this to work, it is also very important to be consistent with your author name. In all existing posts, your name authors have been aligned to FirstName LastName (abbreviations, middle names, initials, first name only have been removed). You are advised to be consistent in future posts if you want this to work.

4. 


 


 


## Customize your own page

Feel free to add anything below the “---” (text, multimedia, as you do in any other blog post). This will show before the list of your works.

In case there is a post that you do not want to show in the list, modify your name in the post to not match the one in the author.md (e.g. use initial for first name, or put a hyphen between first and last name). We may think about creating an exclusion list in the future.


exclusion list

**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**