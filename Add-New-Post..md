## The Posts Folder
As explained on the directory structure page, the _posts folder is where your blog posts will live. These files are generally Markdown or HTML

## Creating Post New Post 

To create a new post, all you need to do is create a file in the _posts directory. you can create the new file directly on github repository.
In order to create new post directly though github.
1. Visit your github repository.
2. Go to _post folder
4. Click "New File" button.
5. Follow below steps to add font matter (the thing inside --- ---) 

How you name files in this folder is important. 

Jekyll requires blog post files to be named according to the following format:

YEAR-MONTH-DAY-title.MARKUP

Where YEAR is a four-digit number, MONTH and DAY are both two-digit numbers, and MARKUP is the file extension representing the format used in the file. For example, the following are examples of valid post filenames:

```
2011-12-31-new-years-eve-is-awesome.md
2012-09-12-how-to-write-a-blog.html
```

## Whats after creating this file?
A post file has two sections. Font Matter and content
First section is [Font matter](https://jekyllrb.com/docs/frontmatter/). 
Every post must have font matter. You never have to write font matter from scratch.
You can pick it from the previous post and edit it.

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

**Layout** chooses the layout for the post. We only have one kind of layout.

**Featured** Set it to true if you would like it to appear in featured slider, otherwise set it to false

**title**  is title of the post. It appears on the post image.

**tags** You can tag the post to categorize them. You have to enclose tags inside "[]". Use "Recent" tag if you want it to appear in footer's Recent post.

**description** : post description. Its should be crisp and consise

**image**: this is important part of the post. Here are some bullet point on how to add images

* You can upload post images by going to assets->post and clicking upload.
* It good idea to name it as title of the post with '-'. i.e. if the post title is "You and I". Images name can be 
"You-and-I.png"
* The image can be of any size. But It should have 3:2 ration of width:height.
* Jpg perform better then png and other image format.
* Try keeping the MB size lesser than 1000kb.
* Try not using very bright background images. Post title will not be visible.

Second Section of it the content.

I have added some actual blogs for example.

You can use these for reference 

https://guides.github.com/features/mastering-markdown/

In fact this wiki page itself is a markdown content. You can this by clicking edit button.

You can keep saving to see how the blog lookes like


