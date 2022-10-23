# Overview
- The SUVHOA website (https://suvhoa.com) is a single-page site powered by [Jekyll](https://github.com/jekyll/jekyll).
  - Thanks to a partnership with Github, Jekyll largely works automatically without much setup.
  - Think of Jekyll as a simplified way of taking plain text and turning it into a full-blown website.
- The SUVHOA website uses a template that follows some basic rules:
  - Each vertical section is a markdown file in **_posts/** directory.
    * They're sorted by 'date' (date doesn't get used anywhere else, it only serves to sort).
  - Each vertical section has its own **color**, **header icon** (or image), **title**, and easy-to-write markdown **body**.
  - You _**can**_ use standard html tags/code within any of the posts/sections, but [Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) is really all you need to be familiar with.

# Quick Start
Need to make a quick adjustment to the site but don't have time to learn new things? No problem!
- There are only **two areas** you really need to know about:
1. The `_config.yml` file controls the site title, description, etc.
2. The `yyyy-mm-dd-subject.md` files under `_posts/` controls the look and content of each section (home, meetings, contact, etc.).

# Changing or Adding Site Content

## Edit Site Settings (config.yml)
As mentioned above, the `_config.yml` file can be used to change site title, keywords, and description.
- This file also contains some other definitions, like default colors, which can be used for backgrounds and fonts. Some examples of this are below.
- I highly recommend reading through this file out if you are getting acquainted with the site. It's basic, but important.

## Edit an Existing Section
To edit an existing section, look for the corresponding `yyyy-mm-dd-subject.md` file in the `_posts/` folder.
- An example would be `2000-01-03-meetings.md` if you wanted to update the section of the site titled `Meetings` with any new information.
- There are a number of ways to edit a file on Github, but easiest is probably to click the 'pencil'/edit button once you are viewing the file.
- Adjust any content (or header info).
- Add any change notes and click the `Commit changes` button.
  - Wait 10-15 minutes and you should see your changes go live.

## Create a New Section
Creating a new section is a fairly straightforward process, you can even copy the contents from another section, but do keep in mind the organization highlighted below as it controls the order.

It is also generally a good idea to keep the `home` post/section ordered first. It may not always be the case that it makes sense to have this section be the first thing a user sees when they arrive, but it is worth noting that the green home/house icon is technically part of the `home` post and it will move wherever that post goes. The icon associated with the `home` post may also experience issues if it moves from the top of the order (needs to be tested). Details on that header icon are described below in the `Important Notes` area.

Keeping the above in mind, to create a new section:
- Create a new file in `_posts/` called `yyyy-mm-dd-subject.md` where:
  - yyyy-mm-dd needs to be set according to the current list of posts (and where you want this one to be included).
  - Example: creating '2000-01-08-newsection.md' would create a new section at the end/bottom of the site. Easy!
  - Now all it needs is some basic configuration info (sometimes called "header" information) and whatever content you'd like.
    - Reminder that code can be copied out of existing sections/files to be used as a template.
- Commit the file and any markdown additions or changes, wait 10-15 minutes, and the section should now be live.

### Some example posts and code:
~~~
  ---
  title: "home"
  bg: white     #defined in _config.yml, can use html color like '#010101'
  color: black  #text color
  style: center
  ---

  # Example headline!
  and so on..
~~~
~~~
  ---
  title: "Art"
  bg: turquoise  #defined in _config.yml, can use html color like '#0fbfcf'
  color: white   #text color
  fa-icon: paint-brush
  ---

  #### A new section- oh the humanity!
~~~

### Important Notes
1. The fa-icon header (located and used in any of the posts files):
  - The property for fa-icon (eg. `fa-icon: paint-brush`) uses a font-awesome icon (in this example, you would see [paint-brush](http://fortawesome.github.io/Font-Awesome/icon/paint-brush/)).
  - You can use any icon from **[this font-awesome icon directory](https://fortawesome.com/sets/font-awesome-4)**.
2. The fa-icon header in the `home` post.
  - This header is not used or needed for the first post/section of the site.
  - The first "divider" icon you see is defined in the first `home` post by using a "hidden" <span> (it's not actually hidden but you won't see the span until you begin editing the post).
    - That <span> section currently looks like:
 ~~~
 <span class="fa-stack subtlecircle" style="font-size:100px; background:rgba(144,238,144,0.1)">
  <i class="fa fa-circle fa-stack-2x text-white"></i>
  <i class="fa fa-home fa-stack-1x text-green"></i>
</span>
 ~~~
  - Keep this "hidden" span in mind should you ever choose to move the `home` post. It should be ok but may cause issues if reordered.

## Changing Section and Font Colors
In each post file you can define `bg: mycolor` and `color: myothercolor` to change the background and text colors for that section respectively.
- **mycolor** can be a quoted html color like `'#0fbfcf'` or a key to a special color defined in `_config.yml` under 'colors'.

## Extra Stuff
- To add in a centered picture, use something like this in a post.md.
```
<center>
<img src="img/icons8-home-512.png" alt="Home Icon" title="Icons8 Home Icon" />
</center>
```