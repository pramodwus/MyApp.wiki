cfunction updatepassword() {
	
	var updateData=createJson();
	var data=JSON.stringify(updateData);
	$.ajax({
	type :'POST',
	crossDomain: true,
	dataType : 'json',
	
	contentType : "application/json",
	url:'updatepassword1',
	headers: {
        'Authorization': $("#token").val() 
    },
	data:data,
	
	success: function (response) {
		if(respone='true'){
			alert("password updated successfully");
		}
		else{
			alert("error in updation");
		}
	}
	}); 
	
	 }



	function createJson() {
	
	var password=$("#password").val();
	var confirmPassword=$("#confirmpassword").val();
	if(password==confirmPassword){
		try{
			alert(password+confirmPassword);
		    var userData = {
			"password" : password,
			};
		}
		catch(e){
		}
	  return  userData;
	}
	else{
		alert("password & Confirm Password does not match");
		
	}
	}
	
</script>
