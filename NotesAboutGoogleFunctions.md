# Note about Google Functions 
# Using Typescript for functions

## Environment Variables
[Google site on using environment variables](https://firebase.google.com/docs/functions/config-env)

```
import { defineString } from "firebase-functions/params";

   const javaBackendUrl = defineString('JAVA_BACKEND_URL', { default: 'http://localhost:8080' });
   const runFunctionUrl = defineString('RUN_FUNCTION_URL', { default: 'http://localhost:5001' });

    const idToken = authHeader.split("Bearer ")[1];
    await client.verifyIdToken({
      idToken: idToken,
	  audience: runFunctionUrl.value(),
    });

   const targetUrl = `${javaBackendUrl.value()}/cataloginfo?catalogname=${encodeURIComponent(catalogName)}`;

```

There are two files:   
* `.env` : This is the production environment variables
* `.env.local`: The is for the emulator

The `.env.local` file, for example is:
```
JAVA_BACKEND_URL = 'http://localhost:8080'
RUN_FUNCTION_URL = 'http://localhost:5001'
```

## Logging

```
import * as logger from 'firebase-functions/logger';

	logger.info(`Fetching catalog info from: ${targetUrl}`, { detail: "extra info" });
```
This produces in the log file 

```
09:24:48
function[us-central1-getCatalogObjectInfo]
{
  "detail": "extra info",
  "severity": "INFO",
  "message": "Fetching catalog info from: http://localhost:8080/cataloginfo?catalogname=dataset%3AActivityThermoCalculationSetup"
}
```

