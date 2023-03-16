# Running code in the cloud
There are generally three methods of running stuff in the cloud:
* Cloud Run - Service

  This is the most generic option. You supply it with an image for it to run. 
  Depending on the active use, cloud run automatically scales the amount of containers needed.

* Cloud Run - Jobs 

  A Cloud Run job starts and executes containers to completion. 
  This can be setup to run on a schedule. 

* Cloud Run - Functions

  These are short-lived single endpoint services.
  They can be triggered through an HTTP request or by a Cloud Event.


***
### Cloud SQL

### Cloud Functions
In order to develop a (python) cloud function locally one must have install "functions_framework



