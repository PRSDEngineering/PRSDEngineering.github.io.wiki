#Video Layout

Each video is hosted by either Youtube channels afiliated with the school only. The two main sources are prteched and prtv.
Some pages are have videos in Youtube embedded playlists. Each single video is its own link, and each playlist will update if changed on Youtube.<br>

The structure for the video box consists of a styled box along with a figure that holds the embedded iframe for the video. You can get the embedded code by going to the video/playlist and click share, then embed tab. Example: <br><br>` <div class="box-2 d">
            <div class="inner-2">
              <div class="wrapper">
                <figure class="img-indent1"><iframe width="EDITABLE SIZE" height="EDIABLE SIZE" src="https://www.youtube.com/embed/videoseries?list=PL8V9gpkljjylNKQr0l2wW85Fhdy3Mawxb" frameborder="0" allowfullscreen></iframe></figure>
                              </div>
            </div>   
          </div>       `<br><br>
It is also possible to add videos hosted by us by using:<br><br>
` <video width="EDITABLE SIZE" height="EDITABLE SIZE" src="YOUR_VIDEO_URL" controls>
</video>`