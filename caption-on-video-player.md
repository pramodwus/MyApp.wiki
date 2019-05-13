									<video id="video" onplay="videoStart()" data-contentid="${activeContent.contentId}" data-sessionid="${activeContent.sessionId}" width="100%" height="400" onended="videoEnd()" crossorigin="" preload="none" autoplay="autoplay" controls controlsList="nodownload">
												<source src="${activeContent.streamingUrl}">
									<track kind="captions" label="English" srclang="en"
										src="https://cdn.plyr.io/static/demo/View_From_A_Blue_Moon_Trailer-HD.en.vtt"
										default />

								</video>