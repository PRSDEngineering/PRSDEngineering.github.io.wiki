# General
## Navigation Bar
The nav bar uses a styled list. If you would like to change the highlighted tab, just change the style in the `<li>` to `<li style="current">` and remember to change the previous so two are not selected. The same applies to the footer nav bar.

## New Classes
All class pages follow the Class Template file, making it easy to create new pages.

## Layout
All pages follow grid.css or grid_new.css and style.css(also imports different css); Inside of these boxes formatting is done with tables that are styled directly on the element. 

## Slideshows

Each slideshow is based off of a simple concept. Each page body triggers the function calling the slideshow to start. Each slideshow file is located in the /js folder. <br><br>
Remember to:
<li> Add script file to page (just change the source of the previous in the template; it is already added)</li>
<li> if using an old script, change the name of the function and variable so they do not write on others</li>
<li> Make sure you have the correct number of images for the array or it will be blank at some points</li>
<li> Arrays start at 0; have counter restart to 0 at 1 less than the number of images you have</li>
<li> Check the `<body>` tag to make sure it has `<body onload="YourFunction()">`


## Forms
Each form on the website is actually a skinned google form allowing it to be easily managed and received into spreadsheet format. If more information is needed for how to do this, <a href="mailto:evanrgallis@gmail.com">contact me</a>
