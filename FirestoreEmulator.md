# Directory
`Angular/DatasetBackgroundServices`

# Signing In
`
  DatasetBackgroundServices git:(master) ✗ firebase login
     Already logged in as edward.blurock@gmail.com
`
# Initialization
Either to update or install the tools
`npm install -g firebase-tools`

To initialize (from scratch or using an existing firebase.json file:
`firebase init emulators`

## firebase.json
```
   {
    "storage": {
    "rules": "storage.rules"  // Path to your storage rules file
    },
    "functions": {
    "source": "functions"  // Path to your Cloud Functions folder
  },
  "emulators": {
    "auth": {
	"host": "localhost",
	"port": 9099
    },
    "functions": {
	"host": "localhost",
	"port": 5001
    },
      "firestore": {
	  "host": "localhost",
	  "port": 8081,
	  "dataDir": "./firestore-data",
	  "rules": "firestore.rules",
	  "indexes": "firestore.indexes.json"
    },
    "hosting": {
      "port": 5002
    },
    "storage": {
	"host": "localhost",
	"port": 9199,
	"storageDir": "./storage-files"
    },
    "ui": {
      "enabled": true
    },
      "singleProjectMode": true,
      "exportOnExit": "./emulator-data"
  },
  "remoteconfig": {
    "template": "remoteconfig.template.json"
  }
   }

```
## Starting
