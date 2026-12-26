Endpoints 	MethodsAllowed 	Auth requirements 	Request payload	                    response payload                        expected status code 	Query params 
/auth 	    Post 	        No	                "username- string                   password - string"	token - string 	    200	
/booking 	Get ,           No                                                      just the id#                            200 
            Post,           No                  All fields except id                all fields including Id                 200
/booking/:id	Get 	    No 	                id -number 	                        firstname, lastname, depositpaid etc. 	 200	                    id,fname,lastanme,checkin, checkout
                put ,       No                  id and all other fields             id and all other fields                  200
                patch,      No                  id and another field                id and all other fields                  200
                Delete      No                  id                                  ""                                       201
/ping 	        Get 	    No 		                                                OK	                                     201	                    N/A






Test Scenarios 		method 
		
Positive 	        valid id 	get 
Positive 	        valid firstname 	get 
Positive 	        proper payload 	post 
Positive 		    query with proper firstname 
Positive 		    query with valid lastname
Negative 		    create employee with invalid or empty name fields 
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
Negative            add a booking without lastname 		
DataValidation      add a booking with number as a firstname 		
Boundary            add a booking with same detaisl as already existing ones 		
Negative 		    Delete Non existant booking
Negative 		    Update non-existant Booking
end-end 	        create, read, update and delete 	all methods 
Authentication      missing authentication token 
Authentication      invalid token 
Data Validation     wrong json structure for bookingdates
Boundary            salary negative


1. How will you generate unique booking data?
    1-A use a post request to generate the new booking # and use it for further testing but for parallel execution use uuid as a firstname or lastname to make it really uniques in addition to booking # 
2. How will you prevent test cases from depending on records created by other tests?
    2-A becasue i will use all the bookings that it have created with it's own booking id. not relying on something that is left by the other testcases. set up will be on it's own for every test case.  
3. How will you clean up records after execution?
    3-A once the execution is over, I will use teardown to delete the booking with ID that i have created 
4. What happens if a test fails halfway through the booking lifecycle?
    4-A teardown function will remove that not conventional teardown but using adding exit method irrepective of failure including un-expected termination 
5. final design Question- 
        5-A fixture scope will be only test function not session 
        . local variable in test store the id that has to be passed to teardown fucntion to delete the booking 
        . no shared variables so that test isolation is ensured 
        . parallel execution is allowed 
