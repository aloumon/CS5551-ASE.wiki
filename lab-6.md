 # Lab  6 •	Understanding the source code – app.js and note.js

# App.js and note.js

### Team Lab Details:

Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE

Claude Aloumon https://github.com/aloumon/CS5551-ASE

### Requirements:

•	Apply what you have learnt by creating a new CRUD API for Customers data with some fields like customer_id, customer_name, customer_email etc. Create methods for adding a new customer, listing all the customers, updating a customer and deleting a customer.
•	Perform the exercise using Yargs Module.

•	 No UI is needed, create functions using the given source code & express framework


## Workflow:
### Step 1 — Create a simple Express App that serves “Hello World”

•	Open terminal/command prompt and type “npm” or “npm -v” to check the installation
•	Create a new directory -> npm init 
	or 
     use an existing node directory
•	To install Express 
•	Create a file index.js as shown below 
•	From the terminal, run “node index.js” 
•	App responds with “Hello World!” for requests to the root URL (/)
•	
•	  This is the proof that the API is created , and that we can communicate with it via the hello endpoint. The CRUD can be built  on this structure in the following steps


### Step 2 — Installing lodash and Yarg package



•	Install npm package ‘lodash’
      Using command $npm i  - - lodash save
•	Installing yargs 
       Using command $npm i  - - yarg save
 

### Step 3 — Create CRUD 

 In this case we use the command const 

### Step 4— Creating  method 

•	   adding a new customer,
we use the command ‘add’
•	 listing all the customers, 
we use the command ‘list’
list, fetch
•	updating a customer
We use the command ‘fetch’ and  ‘Save’
•	deleting a customer.
In this case, we use the command ‘Delete’

### Step 5— Using  Yarg modules


It is the same process and coding with just require(yarg)


For video check this link below :
 
[Click link](https://www.youtube.com/watch?v=GFZpRWZ2BJ4&feature=youtu.be)

All Codes & Files in this link below :
 
[click link](https://github.com/aloumon/CS5551-ASE)

Conclusion: In conclusion, we were able to create an API and  learn how to perform a CRUD using Node.js and Express.