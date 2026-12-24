Endpoints 	Methods Allowed 	Auth requirements 	Request should contain 	output 	expected status code 	Query params 
/auth 	Post 	No	"username- string 
password - string"	token - string 	200	
/booking 	Get , Post , put , patch , Delete 	only Put, Patch  and delete needs Auth 	"for post- 
whole fields like firstname,lastname etc are needed 
for patch- id and another field to be updated "	"Get - Booking ID - number 
Post - all fields including Id
put - all fields 
pacth- all fields "	"200 - allothers 
201- Delete "	Get - firstname,lastname,checkin,checkout
/booking/:id	Get 	No 	id -number 	firstname, lastname, depositpaid etc. 	200	id 
/ping 	Get 	No 		OK	200	N/A






Test Scenarios 		method 
		
Positive 	valid id 	get 
Positive 	valid firstname 	get 
Positive 	proper payload 	post 
Positive 		
Positive 		
Positive 		
Positive 		
Positive 		
Positive 		
Positive 		
Positive 		
Positive 		
Positive 		
Negative 	invalid id - string datatype 	get 
Negative 	invalid firstname -empty 	get 
Negative 	empty payload 	post 
Negative 		
Negative 		
Negative 		
Negative 		
Negative 		
Negative 		
Negative 		
Negative 		
Negative 		
Negative 		
end-end 	create, read, update and delete 	all methods 