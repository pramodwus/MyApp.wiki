var isActActive = $("#act-div-" + sessionId).hasClass('active');
	if(!isActActive) {
		$(".act-div").removeClass('active');
		$("#act-div-" + sessionId).addClass('active');
	}