# Images

To keep all of our pages loading quickly, you need to optimize the original image for web. This can be done by using Photoshop and exporting to web. <br><br>
Also the easiest way to have perfect images is to take them all with the same style of camera or cropping (but doesn't turn out as well).
<br><br>
Another program that I have found, easily resizes or keeps original size and optimizes the image/images in a batch is called FreeSizer. It is also portable if needed. <a href="http://www.freesizer.com/">Download</a>

## Page Banners

Each page banner follows the same format and size. At the top of each page.

## Slideshows

Each slideshow is based off of a simple concept. Each page body triggers the function calling the slideshow to start. Each slideshow file is located in the /js folder. <br><br>
Remember to:
<li> Add script file to page (just change the source of the previous in the template; it is already added)</li>
<li> if using an old script, change the name of the function and variable so they do not write on others</li>
<li> Make sure you have the correct number of images for the array or it will be blank at some points</li>
<li> Arrays start at 0; have counter restart to 0 at 1 less than the number of images you have</li>
<li> Check the `<body>` tag to make sure it has `<body onload="YourFunction()">`