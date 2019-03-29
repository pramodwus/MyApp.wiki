<script>
$("#file-input").change(function(){

    readURL(this);
});
function readURL(input) {
    if (input.files && input.files[0]) {
        var reader = new FileReader();
                  if(input.files[0].size>1048576) {
                      alert('File size is larger than 1MB!');
                      return;
                  }
                  if(input.files[0]['type'] != 'image/jpeg' && input.files[0]['type'] != 'image/png' && input.files[0]['type'] != 'image/jpg'){
                      alert("Please select png,jpg or jpeg image.");
                     return;
                   }     
                  
        reader.onload = function (e) {
            $('.profile-image').attr('src', e.target.result);
        }

        reader.readAsDataURL(input.files[0]);
    }
}

function updatepassword() {
	
	var updateData=createJson();
	if(updateData != false)
		{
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
    }


	function createJson() {
	
	var password=$("#password").val();
	var confirmPassword=$("#confirmpassword").val();
	  var passwordvalid = /^.*(?=.{8,})(?=.*\d)(?=.*[a-z])(?=.*[A-Z])(?=.*[@#$%&]).*$/;
	  alert(password.length);
	  if(password== null || password.length<=0)
		  {
		  alert("New Password cannot be empty");
		  return false;
		  }
	  if(confirmPassword== null || confirmPassword.length<=0)
	  {
		  alert("Confirm pssword cannot be empty");
	  return false;
	  }
	
	if(password==confirmPassword ){
	    if(passwordvalid.test(password))
	    	{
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
	    else
	    	{
	    	alert("Must be at least 8 characters 1 number, 1 lowercase, 1 uppercase letter , 1 special character from @#$%&");
	    	return false;
	    	}
	  }
	else{
		alert("password & Confirm Password does not match");
		return false;
	}
	}
	
</script>