# What is Jolt?

Jolt is a platform or software that we use to transform one JSON format into another JSON format. We are specifications that we called 'spec' according to which our one format is converted into another format.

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

Used to add values ​​and apply functions to a JSON.

### 7. modify-overwrite-beta

Used to override values ​​and apply functions to a JSON.

Example:

Input JSON:

     {  
         "fullName": "Vitor Aquiles Sordi"
     }

Output JSON:

     {  
         "name": "Vitor",  
         "lastName": "Sordi"
     }

Transformation:

     [
       {
         "operation": "modify-overwrite-beta",
         "spec": {
           "fullName": "=split(' ',@(1,fullName))",
           "name": "=firstElement(@(1,fullName))",
           "lastName": "=lastElement(@(1,fullName))"
         }
       },
       {
         "operation": "remove",
         "spec": {
           "fullName": ""
         }
       }
     ]


# Wild cards that we use for the transformations are:

### ' * '

References all fields and objects in a JSON without having to make their names explicit in the transformation.

Usage: LHS
Operations: shift, remove, cardinality, modify-default-beta e modify-overwrite-beta

### ' & '

It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation. This wildcard is based on the navigation made during the transformation.

Usage: RHS
Operation: shift

### ' $ '

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

Usage: LHS
Operations: shift

### ' # '

If used in LHS, it has the function of entering values ​​manually in the output JSON.

In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

Usage: LHS e RHS
Operations: shift

### ' @ '

References the value of a field or object contained in the input JSON, but has different effects depending on its usage.

Usage: LHS e RHS
Operations: shift (LHS e RHS), modify-overwrite-beta (RHS) e modify-overwrite-beta (RHS).

### ' | '

It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

Usage: LHS
Operations: shift

# Functio that we use with modify-overwrite-beta and modify-default-beta operations:

### Functions for Lists:
* **=append:** Appends a value to the end of a list.
* **=prepend:** Prepends a value to the beginning of a list.
* **=size:** Returns the size or length of a list.
* **=firstElement:** Returns the first element of a list.
* **=lastElement:** Returns the last element of a list.
* **=sort:** Sorts a list of values in ascending order.
* **=reverse:** Reverses the order of elements in a list.
* **=distinct:** Removes duplicate elements from a list.
* **=slice:** Extracts a sub-list based on start and end indices.

### Functions for Strings:

* **=concat:** Concatenates multiple strings together.
* **=substring:** Extracts a substring based on start and end indices.
* **=toUpperCase:** Converts a string to uppercase.
* **=toLowerCase:** Converts a string to lowercase.
* **=trim**: Removes leading and trailing whitespace from a string.
* **=replace:** Replaces occurrences of a specified substring with another substring.
* **=split:** Splits a string into an array based on a delimiter.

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





# Special Transfromations:

### 1. When you traverse a list of maps using * and & wildcard you will get idexes as a key

Input Json:

     {
       "product": [
         {
           "name": "Product Example",
           "value": 10,
           "weight": 25
         },
         {
           "name": "Product Example 2",
           "value": 20,
           "weight": 55
         }
       ]
     }

Transformation:

     [
       {
         "operation": "shift",
         "spec": {
           "product": {
             "*": "product.&"
           }
         }
       }
     ]

Output Json:

     {
       "product" : {
         "0" : {
           "name" : "Product Example",
           "value" : 10,
           "weight" : 25
         },
         "1" : {
           "name" : "Product Example 2",
           "value" : 20,
           "weight" : 55
         }
       }
     }

### 2. String Concatantion in shift operator

Input Json:

     {
       "Rating": 1,
       "SecondaryRatings": {
         "Design": 4,
         "Price": 2,
         "RatingDimension3": 1
       } 
     }

Transformation:

     [
       {
         "operation": "shift",
         "spec": {
           "Rating": "rating-primary",
           //
            // Turn all the SecondaryRatings into prefixed data
            // like "rating-Design" : 4
           "SecondaryRatings": {
             // the "&" in "rating-&" means go up the tree 0 levels,
              // grab what is ther and subtitute it in
              "*": "rating-&"
           }
         }
       }
     ]

Output Json:

     {
       "rating-primary" : 1,
       "rating-Design" : 4,
       "rating-Price" : 2,
       "rating-RatingDimension3" : 1
     }

### 3. If want to change key name but not the data present inside that map

Input Json:

```
{
  "SecondaryRatings": {
    "Design": 4,
    "Price": 2,
    "RatingDimension3": 1
  }
}
```

Transformation:

```
[
  {
    "operation": "shift",
    "spec": {
      "SecondaryRatings": "Rating"
    }
  }
]
```

Output Json:

```
{
  "Rating" : {
    "Design" : 4,
    "Price" : 2,
    "RatingDimension3" : 1
  }
}
```
