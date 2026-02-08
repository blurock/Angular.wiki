In order to set up authorization, a few commands are needed.

First the credentials have to be assigned to `GOOGLE_APPLICATION_CREDENTIALS`:
`export GOOGLE_APPLICATION_CREDENTIALS=/opt/google-cloud-sdk/blurock-database-d459a6823e7d.json `  

more details are found on the [docs page](https://docs.cloud.google.com/docs/authentication/application-default-credentials).
Creating the json file is found [here](https://docs.cloud.google.com/sdk/gcloud/reference/auth/application-default/login)

To set the TOKEN to be used in the command, run (this is for the emulator functions):

`TOKEN=$(/opt/google-cloud-sdk/bin/gcloud auth print-identity-token --audiences="http://localhost:5001")`


An example curl command:

```
curl -X POST http://127.0.0.1:5001/blurock-database/us-central1/getCatalogObjectInfo \                   
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "catalogname": "dataset:ActivityThermoCalculationSetup"
  }'

```

