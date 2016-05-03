## Problems

<li> Occasionally will crash on mobile Safari due to load timeout </li>

## Reasons for Use

<li> Allows 99% of browsers to load page and render image heavy pages behind the animation </li>

## Documentation

Only 2 Pages use this loader.

<li> Courses Main Page (classes.html) </li>
<li> Facilites (about.html) </li>

The code that allows for this to work is commented on in the html document. <br><br>
For reference, it uses a script to detect if the page is finished loading.<br>
<br><br>

The HTML required to make this work is placed at the very top of the body.<br><br>
`<div id="loader-wrapper">

<div id="loader"></div>

<div class="loader-section section-left"></div>

<div class="loader-section section-right"></div>

</div>

` <br><br>
Also make sure that the loader and main page is separated into their individual divs. <br><br>
`<div id="loader"> Loader Code </div> <div id=content"> Code for Whole Page </div>`