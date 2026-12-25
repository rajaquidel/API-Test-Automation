Endpoints 	MethodsAllowed 	Auth requirements 	Request should contain 	            output 	                                expected status code 	Query params 
/auth 	    Post 	        No	                "username- string                   password - string"	token - string 	    200	
/booking 	Get ,           No                                                      just the id#                            200 
            Post,           No                  All fields except id                all fields including Id                 200
/booking/:id	Get 	    No 	                id -number 	                        firstname, lastname, depositpaid etc. 	 200	                    id,fname,lastanme,checkin, checkout
                put ,       No                  id and all other fields             id and all other fields                  200
                patch,      No                  id and another field                id and all other fields                  200
                Delete      No                  id                                  ""                                       201
/ping 	        Get 	    No 		                                                OK	                                     200	                    N/A






Test Scenarios 		method 
		
Positive 	        valid id 	get 
Positive 	        valid firstname 	get 
Positive 	        proper payload 	post 
Positive 		    query with proper firstname 
Positive 		    query with valid lastname
Positive 		    create employee with invalid or empty name fields 
Positive 		    delete the existing booking
Positive 		
Integration  	    create a new booking and verify the entry exists	
Integration         delete the existing booking and check it does not exists 		
Integration         updates a booking and make sure it chnages as expected  		
Authentication	    update booking with proper tokens from auth
Positive 		
Negative 	        invalid id - string datatype 	get 
Negative 	        invalid firstname -empty 	get 
Negative 	        empty payload 	post 
Negative 		    query with empty lastname 
Negative 		    update a booking with invalid total price 
Authentication      update booking without token from auth and make sure we are getting 401 
Integration         Delete booking with delete and use get to check it does not exist 		
Boundary            add a booking with zerodeposit or very minimal deposit 		
Boundary            add a booking without lastname 		
DataValidation      add a booking with number as a firstname 		
Boundary            add a booking with same detaisl as already existing ones 		
Negative 		
Negative 		
end-end 	        create, read, update and delete 	all methods 


1. How will you generate unique booking data?
    1-A use a post request to generate the new booking # and use it for further testing 
2. How will you prevent test cases from depending on records created by other tests?
    2-A becasue i will use all the bookings that i have created with my booking id 
3. How will you clean up records after execution?
    3-A once the execution is over, I will use teardown to delete the booking with ID that i have created 
4. What happens if a test fails halfway through the booking lifecycle?
    4-A teardown function will remove that 