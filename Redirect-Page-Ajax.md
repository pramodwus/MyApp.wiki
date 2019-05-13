function saveSection() {
	if (sectionNameValidation()) {
		var data = $("#sectionForm").serialize();
		$.ajax({
			type : 'POST',
			url : 'savecoursesection',
			data : data,
			success : function(data) {
				location.href = 'addEditCourseMaterial?courseId='+parseInt($.trim($("#courseid").val()));
				/*$("#sectionName").val("");
				var sectionData = data.split("####");
				var isupdate = sectionData[0].trim()
				var sectionId = sectionData[1].trim();
				var sectionName = sectionData[2].trim();
				var courseId = $("#courseid").val();
				if (isupdate == 1) {
					$("#sectionNameText" + sectionId).text(sectionName);
				} else {
					addSection(sectionId, sectionName, false);
				}*/
			}
		});
		$("#sectionPop").modal('hide');
	}
}