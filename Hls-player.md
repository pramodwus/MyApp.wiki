 <link href="https://unpkg.com/video.js@6.7.1/dist/video-js.css" rel="stylesheet">
    <script src="https://unpkg.com/video.js@6.7.1/dist/video.js"></script>
    <script src="https://unpkg.com/@videojs/http-streaming@0.9.0/dist/videojs-http-streaming.js"></script>

		<video  id="video"	onplay="videoStart()" data-contentid="${activeContent.contentId}" data-sessionid="${activeContent.sessionId}" width="100%" height="400" controls autoplay onended="videoEnd()">
												   <source src="${activeContent.content}">
												</video>


					  
                    <video-js id="video" class="vjs-default-skin group1-video"  width="640"  height="268"  onplay="videoStart()" data-contentid="${'$'}{contentId}" data-sessionid="${'$'}{sessionId}"  controls autoplay onended="videoEnd()" >
                                  <source src="${'$'}{streamingUrl}" type="application/x-mpegURL">
                                   </video-js>
<script>
    var player = videojs('my_video_1');
</script>