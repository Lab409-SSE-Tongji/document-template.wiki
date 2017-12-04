This article describes how to add images to documents (Requirement Specification, Outline Design, Detail Design) in repository wiki.

First, find the wiki repository link after a page is created.

For github:

![github wiki](images/github-wiki-location.png)

For gitlab:

![gitlab wiki1](images/gitlab-wiki-location-1.png)

![gitlab wiki2](images/gitlab-wiki-location-2.png)

Next, clone the wiki repository:

> git clone *your wiki repository*

Add a image folder in the repository:

> mkdir images

Then, add the images in the image folder:

> cp *your image* images/*your image name*

Finally, add the images into the markdown file:

> ![image tag](images/*your image name*)