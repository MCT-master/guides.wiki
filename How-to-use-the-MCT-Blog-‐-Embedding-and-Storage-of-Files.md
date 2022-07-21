**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**

<br>

## Storage of Files for the MCT Blog

Blog posts do not only contain text. Most of the time posts integrate images, videos, audio, code, and other documents. Contents that you source elsewhere can be embedded in blog posts (e.g. videos from Youtube or Vimeo, audio from Soundcloud) by giving credit to the original creator. 

Original contents that you create for the blog **must** be stored either in the blog GitHub repository or in the MCT Shard G Drive for two reasons:
* [GDPR](https://gdpr-info.eu/) compliance - although all data published in the blog is classified as [Green](https://www.uio.no/english/services/it/security/lsis/data-classes.html), we need to retain full control and ownership of the data in accordance with EU General Data Protection Regulation. The GitHub repository of the MCT Blog and the MCT Shared Drive are GDPR compliant, while our own private GitHub and Google drive are not.

* Sustainability - the MCT-master GitHub repository or in the MCT Shard G Drive are directly managed by MCT Students and Teachers. When and how things will change depend by us, we have full control over it. For instance, if we decide to move a certain type of data to another sub-folder, we can easily update all existing blog posts automatically. Instead on the long-term, blog data stored in third party repositories can get lost (broken links, embedding disabled, etc.), and there is no way to automate an eventual update (we have to manually check all posts).

Therefore, do not use any of your personal cloud storage services or open hosting services to host data for the MCT Blog. Also multimedia material that you source online, especially images, are not likely to remain there forever. It is recommended that you download them (if allowed) and upload the files (after renaming, more on this later) on the GitHub repository or in the MCT Shard G Drive. In the blog post, you should always give credits to the original authors.

<br>

### File Naming

All files that you upload in the GitHub repository (under the `asset` folder) or in the MCT Shard G Drive for embedding in a blog post must be names according to the following format `YYYY_MM_DD_username_filename.extension`where *YYYY* is the year of the associate blog post, *MM* is the month of the associate blog post, *DD* is the day of the associate blog post, *username* is your UiO username, *filename* described the contents of the file, and *.extension* is the extension associated with the file type (e.g. .jpg, .mp4, .mp3, etc.). *MM* and *DD* should always be two digits (i.e. do not use *2020_1_1_username_filename.extension* for the first of January 2020, but *2020_01_01_username_filename.extension*). Spaces or special characters are not allowed in the file names. It is possible that files are associated or embedded in more than one blog post, in that case the date should be related to the oldest blog post (i.e. where you embedded or lined the files first).

<br>

### File Storage

Files must be stored in the folders specified in the following guidelines. You should always use the existing folders and never create new folders or sub-folders. Upload files that are only embedded, integrated or linked in blog posts. Uploaded files that are not integrated in any blog post must be removed.

- **Images below 300 KB** - Images below 300 KB can be stored in the sub-folder of the GitHub repository `/assets/image/` . Only the following file extensions are allowed: *.jpg*, *.jpeg*, *.svg*, *.webp* and *.png*. After copying the image to the folder you have to commit and push the changes to the online repository. It is recommended that you do this when the together with your post, when this is ready for publication. Most, if not all, images for your blog post should be within the 300 KB limit. Images for the web are usually optimized to be small in size, allowing fast page loading and requiring less data to be transmitted. We recommend using *.jpg* for most images, since you can reduce the file size by both resizing the image and by changing the [quality](https://docs.gimp.org/en/gimp-tutorial-quickie-jpeg.html) parameter. It is very important that you optimize the size of the features image you select for your blog post (ideally not more than 100 KB and 300x300 pixels). Pictures taken with your mobile phone or digital cameras must be significantly resized (original size likely to be of several MB). There is no reason to embed an image of several megapixels when most screens has way less than one megapixel to display an image. To resize and compress images you can use [GIMP](https://www.gimp.org/downloads/).

- **Images above 300 KB** - Sometime you may want to share in your blog post high resolution images. These can be of any size and any extension. You can make large images available for download (recommended), or embed with an **iframe** allowing users to zoom in and see the details of the image. An exception to this rule are GIF images, which are usually large in file size but suitable for embedding. Images exceeding 300 KB must be stored in `MCT Shared Drive/MCT Blog/assets/image/'. You can upload files in the MCT Shared Drive using your browser after logging in to the [UiO G Suite](https://www.uio.no/english/services/it/store-collaborate/gsuite/). After uploading the file, you need to make it publicly accessible through their link. To do this, right click on the file, select *Get shareable link* and change *Restricted* to *Anyone with the link* (the permission on the right should stay to *Viewer*). You can do this for multiple files at once by selecting more files and right clicking on one of them.

- **Audio, Videos and Documents** - Audio, video and document files should be stored in the respective sub-folders of `MCT Shared Drive/MCT Blog/assets/`. If you think that your file does not belong to any of these categories, use the folder *other*. When uploading multimedia files always keep in mind that you should use compressed formats (such as .mp3 for audio and .mp4 for video) if you plan to embed and stream those files though the blog. You can still achieve good audio and video quality adjusting the compression settings. Instead you can use uncompressed formats (large files) for audio and video contents only available for download through the blog (after being zipped). After uploading the file, you need to make it publicly accessible through their link. To do this, right click on the file, select *Get shareable link* and change *Restricted* to *Anyone with the link* (the permission on the right should stay to *Viewer*). You can do this for multiple files at once by selecting more files and right clicking on one of them.

- **Code** - When sharing code through the blog it may not be possible to comply with all the guidelines stated above. In particular, you may have more than one file as part of a program, and following the naming format detailed above may be very impractical. Instead, you should keep all your source files in a folder named `YYYY_MM_DD_username_foldername`. If you want to make your code available for download through the blog, zip the folder, and store the resulting file `YYYY_MM_DD_username_foldername.zip` in `MCT Shared Drive/MCT Blog/assets/code/`. After, you need to make it publicly accessible through their link by selecting *Get shareable link* and change *Restricted* to *Anyone with the link* (the permission on the right should stay to *Viewer*). Instead, if your code can be executed within the browser (such as a JavaScript program you wish to embed in your post using some HTML coding), do not compress the folder, but copy it in /assets/code/ of the GitHub repository (and remember to commit and push the changes). If you need to access or link this code externally (i.e. outside the blog) you can add your folder and file name to the following URL `https://raw.githubusercontent.com/MCT-master/mct-master.github.io/master/assets/code/`.

[![filenaming and storage](assets/img/videotut/mct_guides_blog_previmg_part3_step0.jpg)](https://uio-my.sharepoint.com/:v:/g/personal/stefanof_uio_no/ES31LZGnH1RDmA7GB2iKnbgBf4tsjYW4VA1OJf_PC3GGLg?e=pThdwp)

<br>

## Embedding Multimedia Files

- **Understanding the DRIVE_FILE_ID** In order to embed or link files stored in the MCT Shared Drive you need get the `DRIVE_FILE_ID` of the file that you uploaded. To do this, right click on the file in the MCT Shared Drive, select *Get shareable link*. The `DRIVE_FILE_ID` is the long alpha-numeric string between `https://drive.google.com/file/d/` and `/view?usp=sharing`. Mind that the string may contain also hyphens. The `DRIVE_FILE_ID` must be used in the code snippets provided below. The sharable link you get from in the MCT Shared Drive is not suitable for embedding the file nor for creating direct download links. The `DRIVE_FILE_ID` of a specific file in the MCT Shared Drive will never change even if you rename it or if you move it to a different folder, i.e. you do not have to update the Markdown or HTML code of your blog post. This is not valid for files stored in the GitHub repository. If these are renamed or moved, you must update the link in the the Markdown or HTML code of your blog post.

- **Direct Download** - To create a direct download link for a file stored in the MCT Shared Drive use the following Markdown code  
   ```  
   [download link text](https://drive.google.com/uc?export=download&id=DRIVE_FILE_ID)
   ```
   where *download link text* is the text of the hyperlink.

- **Embedding images using Markdown** - To embed an image in Markdown use the following code
   - For images stored in the GitHub repository
     ```  
     ![Alternate Text](/assets/image/YYYY_MMDD_username_filename.jpg "Image Title")
     ```
   - For images stored in the MCT Shared Drive repository
     ```  
     ![Alternate Text](https://drive.google.com/uc?&id=DRIVE_FILE_ID "Image Title")
     ```
     where, *Alternate Text* is the text that will be displayed in the browser if the image is not found at the specified address (e.g. wrong or broken link), and *Image Title* is the title (optional) that will be displayed next to the pointer when hovering over the image. When visualizing the post using Markdown Preview Enhanced, you can right-click on the post and use the Image Helper to further simplify this process (do not use the image upload option as these will be uploaded elsewhere and not in the GitHub repository or in the MCT Shared Drive).

- **Embedding images using HTML** - Embedding an image using HTML allows you to have better control over the image size, layout, and you can add a caption as well. To embed an image in HTML create use the following code
   - For images stored in the GitHub repository
     ```  
     <figure style="float: none">
        <img src="/assets/image/YYYY_MMDD_username_filename.jpg" alt="Alternate Text" title="Image Title" width="auto" />
        <figcaption>Caption Text</figcaption>
     </figure>
     ```
   - For images stored in the MCT Shared Drive repository
     ```  
     <figure style="float: none">
        <img src="https://drive.google.com/uc?&id=DRIVE_FILE_ID" alt="Alternate Text" title="Image Title" width="auto" />
        <figcaption>Caption Text</figcaption>
     </figure>
     ```
     where, *Alternate Text* is the text that will be displayed in the browser if the image is not found at the specified address (e.g. wrong or broken link). *Image Title* is the title (optional) that will be displayed next to the pointer when hovering over the image, and *Caption Text* is the caption (optional but recommended) displayed below the image. 

     The `style="float: none"` can be used to specify the horizontal alignment of the figure and of the caption. To do this, simply specify `right`, `left` or `none` (for middle) in the space following `float: `. 

     The *width* field allows for detailed control of the image size. It is sufficient to specify the width since the content always preserves its aspect ratio. If set to *auto* the image will be sized to occupy as much space as possible, usually, the entire width of the text column, and the image will be dynamically resized when increasing-decreasing the size of the browser window (this will change the width of the text column). If set to a *percentage* (e.g. *50%*), the image will be sized to occupy exactly the specified percentage of the text column and also in this case it will be dynamically resized when increasing-decreasing the size of the browser window. Finally, if set to a specific *number*, you specify the exact size of the image in pixels (not dynamically resized). For more information, check out the documentation of the following HTML tags: [\<img\>](https://www.w3schools.com/tags/tag_img.asp), [\<figure\>](https://www.w3schools.com/tags/tag_figure.asp), and [\<figcaption\>](https://www.w3schools.com/tags/tag_figcaption.asp).

- **Featured image in the frontmatter** - Featured images must be small enough in size to be stored in the GitHub repository. Featured images stored in MCT Shared Drive take significantly longer to load (use this only for testing purposes - if needed - during the development phase of your blog post). For the features image in the frontmatter of a blog post use the following code
   - For images stored in the GitHub repository
     ```  
     image: /assets/image/YYYY_MMDD_username_filename.jpg
     ```
   - For images stored in the MCT Shared Drive repository (only for temporary testing purposes)
     ```  
     image: https://drive.google.com/uc?&id=DRIVE_FILE_ID
     ```
  
- **Embedding audio using HTML** - To embed audio in HTML use the following code
     ```
     <figure style="float: none">
       <audio controls>
         <source src="https://drive.google.com/uc?&id=DRIVE_FILE_ID" type="audio/mpeg">
         Alternate Text
       </audio>
       <figcaption>Text Caption</figcaption>
     </figure>
     ```
     where, *Alternate Text* is the text that will be displayed if the browser does not support the HTML audio tag or if the audio file is not found at the specified address (e.g. wrong or broken link), and *Caption Text* is the caption (optional but recommended) displayed below the audio player. The field *type* must be aligned with the actual audio file format (e.g. *audio/mpeg* for file.mp3 and *audio/wav* for file.wav). As stated above, we recommend a compressed format for audio embedding. We recommend using the HTML <figure> tag to have better control over the alignment of the audio player in the post layout and for including the caption. For more options and attributes (such as volume, autoplay, loop, etc.) check out the documentation of the HTML [\<audio\>](https://www.w3schools.com/html/html5_audio.asp) element.

- **Embedding videos using HTML** - To embed videos in HTML use the following code
   - For videos with size below 100 MB
     ```
     <figure style="float: none">
       <video width="auto" controls>
         <source src="https://drive.google.com/uc?&id=DRIVE_FILE_ID" type='video/mp4'>
         Alternate Text
       </video>
       <figcaption>Caption Text</figcaption>
     </figure>
     ```
     where, *Alternate Text* is the text that will be displayed if the browser can not display the video or if the video is not found at the specified address (e.g. wrong or broken link) and *Caption Text* is the caption (optional but recommended) displayed below the video. The field *type* must be aligned with the actual video file format (e.g. *video/mp4* for file.mp4). As stated above, we recommend compressed format for audio embedding. We recommend using the HTML <figure> tag to have better control on the alignment of the audio player in the post layout and for including the the caption. For the *width* and *height* fields, refer to the information above related to Embedding images using HTML. For more options and attributes (such as autoplay, loop, etc.) check out the documentation of the HTML [\<video\>](https://www.w3schools.com/html/html5_video.asp) element. You must ensure that your mp4 media format is supported by most browsers (e.g. MPG H264 AAC). If you are not sure, or if your video does not playback properly (e.g. audio only), consider transcoding it to standard mp4 using this online [service](https://cloudconvert.com/). After uploading videos to the MCT Shared Drive, you must wait for several minutes for the online video preview to be generated (it can be up to one hour for video files of about 1 GB).

   - For videos with size above 100 MB
     ``` 
     <figure style="float: none">
        <iframe src="https://drive.google.com/file/d/DRIVE_FILE_ID/preview" width="auto" frameborder="0" allowfullscreen></iframe>
        <figcaption>Caption Text</figcaption>
     </figure>
     ```
     where, *Caption Text* is the caption (optional but recommended) displayed below the video. We recommend using the HTML <figure> tag to have better control over the alignment of the audio player in the post layout and for including the caption. For the *width* and *height* fields, refer to the information above related to Embedding images using HTML. However this time these are related to *iframe* rather than to the video. Since the *iframe* does not know the resolution of the video, if *width* is left to auto the video may appear fairly small in the post. It is recommended to set *width* and *height* to the exact resolution of your video file (e.g. width=1280 height=800) or to smaller values scaled down proportionally (e.g. width=768 height=480). You may have to set the value  For more options and attributes check out the documentation of the HTML [\<iframe\>](https://www.w3schools.com/html/html_iframe.asp) element.

[![embedding images](assets/img/videotut/mct_guides_blog_previmg_part3_step1.jpg)](https://uio-my.sharepoint.com/:v:/g/personal/stefanof_uio_no/EVFHVWOVohdFgQy05Lk-Y2sB3anSxffcKoJkcwrtBQW7dw?e=aD117Z)

<br>

**[< Back to "How to use the MCT Blog"](https://github.com/MCT-master/Guides/wiki/How-to-use-the-MCT-Blog)**