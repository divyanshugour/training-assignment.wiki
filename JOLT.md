# What is Jolt?

### Jolt is a platform or software that we use to transform one JSON format into another JSON format. We are specifications that we called 'spec' according to which our one format is converted into another format.

# Operations that we can perform using Jolt:

### 1. shift

Changes the structure of a JSON, keeping the values contained in that same JSON file. Its use consists in navigating the JSON structure to the field or object that we want to get its value and then inform where this value should be placed in the new JSON that we want.

### 2. default

Used to add new fields or objects in a JSON, if they do not already exist. Its use consists in navigating the JSON structure to the desired level and inserting the field or object with its respective value.

### 3. sort

Used to sort fields and object in a JSON in alphabetical order.

### 4. remove

Used to remove fields or objects from a JSON. Its use consists in navigating the input JSON structure to the desired level and inform the field to be removed.

### 5. cardinality

Used to transform simple fields and objects into lists of objects and vice-versa.

### 6. modify-default-beta
### 7. modify-overwrite-beta

# Wild cards that we use for the transformations are:

### ' * '
### ' & '
### ' $ '
### ' # '
### ' | '

# Example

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