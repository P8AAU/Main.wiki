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
To connect to the cloud SQL database from your local environment follow the steps [here](https://cloud.google.com/sql/docs/postgres/connect-instance-auth-proxy)


### Cloud Functions
In order to develop a (python) cloud function locally one must have install the "functions_framework" pacakge. 
See [this](https://github.com/GoogleCloudPlatform/functions-framework-python#quickstart-cloudevent-function) for information about how to write and run a cloud function locally.

Be aware that messages sent in a Pub/Sub queue are base64 encoded and must be decoded using `base64.b64decode(cloud_event.data["message"]["data"]).decode()`

To deploy your function you must have the `gcloud cli` installed and connected to the aaulys project.  
Then run the command `gcloud functions deploy <NAME> --gen2 --runtime=python310 --region=<REGION> --source=. --entry-point=<ENTRYPOINT_FUNCTION> --trigger-topic=<TRIGGER_TOPIC>`
(`--trigger-topic=<TRIGGER_TOPIC>` can be omitted on redeployment) 

To use the cloud SQL database from the cloud function, you must edit the function in the google cloud console at:  
`https://console.cloud.google.com/run/deploy/<REGION>/<FUNCTION_NAME>?project=aaulys`
and add the connection manually before a connection can be established. 

