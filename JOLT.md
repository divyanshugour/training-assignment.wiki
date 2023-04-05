We have an input JSON containing information about Clients:


     { 
       "client": { 
           "name": "Sample Client", 
           "email": "sample-client@email.com", 
           "ssn": "123.456.789.10", 
           "birthDate": "02/15/1985", 
           "address": "Sample Client street, 123",
           "country": "United States",
           "number": "8888-8888"
       } 
     }


And we want a new JSON with the following structure:


     {
       "customer" : {
         "fullName" : "Sample Client",
         "birthDate" : "02/15/1985",
         "address" : {
           "street" : "Sample Client street, 123",
           "country" : "United States"
         },
         "phoneNumber" : "8888-8888",
         "mobileNumber" : "8888-8888"
       }
     }


Our transformation will be:


     [
       {
         "operation": "shift",
         "spec": {
           "client": {
             "name": "customer.fullName",
             "birthDate": "customer.birthDate",
             "address": "customer.address.street",
             "country": "customer.address.country",
             "number": ["customer.phoneNumber", "customer.mobileNumber"]
           }
         }
       }
     ]