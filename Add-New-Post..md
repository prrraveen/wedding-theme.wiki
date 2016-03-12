## The Posts Folder
As explained on the directory structure page, the _posts folder is where your blog posts will live. These files are generally Markdown or HTML

## Creating Post New Post 

To create a new post, all you need to do is create a file in the _posts directory. you can create the new file directly on github repository.
In order to create new post directly though github.

1. Visit your github repository.

2. Go to _post folder

3. Click "New File" button.

4. Follow "Naming Post File" section below to name your file.  

4. Follow "Adding Font Matter" section below to add font matter (the thing inside --- ---) 

## Naming Post File
How you name files in this folder is important. 

Jekyll requires blog post files to be named according to the following format:

YEAR-MONTH-DAY-title.MARKUP

Where YEAR is a four-digit number, MONTH and DAY are both two-digit numbers, and MARKUP is the file extension representing the format used in the file. For example, the following are examples of valid post filenames:

```
2011-12-31-new-years-eve-is-awesome.md
2012-09-12-how-to-write-a-blog.html
```

### Whats after creating this file?

A post file has two sections. Font Matter and content
First section is [Font matter](https://jekyllrb.com/docs/frontmatter/). 

## Adding Font Matter

Every post must have font matter. You never have to write font matter from scratch.
You can pick it from the previous post and edit it.

In fact you can just copy the below font matter into your newly created file(**DON'T FORGET TO COPY Dashes --- above and below the file**). 

Wedding theme font-matter must have below variable 

```
---
layout : post
featured: true
title : Say Hellow to Rajasthan
tags : [Recent,Wedding-News]
description: .. So I stole his last name.
image: /assets/images/post/image5.jpg
---

```

You can Toggle between edit mode and preview to see how your blog will look like

### Font Matter variables explained 

**Layout** chooses the layout for the post.You don't have to change it. It should be post.

**Featured** Set it to true if you would like it to appear in featured slider, otherwise set it to false

**title**  is title of the post. It appears on the post image.

**tags** You can tag the post to categorize them. You have to enclose tags inside "[]". Use "Recent" tag if you want it to appear in footer's Recent post.

**description** : post description. Its should be crisp and consise

**image**: this is important part of the post. Here are some bullet point on how to add images

* You can upload post images by going to assets->post and clicking upload.
* It good idea to name it as title of the post with '-'. i.e. if the post title is "You and I". Images name can be "You-and-I.png"

Replace the previous image name with the new image.

### Here are some points to note before adding a image
* The image can be of any size. But It should have 3:2 ration of width:height.
* Jpg perform better then png and other image format.
* Try keeping the MB size lesser than 1000kb.
* Try not using very bright background images. Post title will not be visible.


## Adding Content 

Second Section of the post file is content section.

You can use these for reference to write content in markdown. 

https://guides.github.com/features/mastering-markdown/

Here is some example post content you can copy - paste to start with.

```
The MoveIt! development team would like to wish you a very happy new year and bring new tidings. We have:


### A MoveIt! 2013 Montage Movie


<iframe width="710" height="315" src="https://www.youtube.com/embed/dblCGZzeUqs" frameborder="0" allowfullscreen></iframe>


### A new website


[(http://moveit.ros.org)](http://moveit.ros.org)

We have listened to your feedback and added:




  * [MoveIt! Blog](/blog/) - we will highlight features, apps, robots and demos here (so please send them in regularly)


  * [New documentation](/documentation/)


  * [New tutorials](/documentation/tutorials/) - Sphinx-based tutorials living next to the code so they are easier to maintain


  * [Robots using MoveIt!](/robots/) page


  * [FAQs page](/documentation/faqs/) - where we will collect the most frequently asked questions (and answers)


  * [Status](/about/moveit-status/) page highlighting the status of different components in MoveIt!


We are also inviting members of the community to sign up as official maintainers of the MoveIt! packages and associated interfaces for different robots so that we can get stable MoveIt! interfaces to a wide variety of robots.

We look forward to the next year of moving it!!

```

You can Toggle between edit mode and preview to see how your blog will look like


## Finally

* Save the file by adding a commit message.
* Visit to the website url
* the new post will be visible in the post page.