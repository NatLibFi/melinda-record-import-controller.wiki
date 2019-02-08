## Functionality
1. Poll for blobs: **GET /blobs/**
   1. If the blob state is **PENDING_TRANSFORMATION**
      1. Retrieve the profile specified in blob metadata: **GET /profiles/{id}**
      1. Dispatch a transformer container as specified in profile (`transformation.image`, `transformation.env`)
      1. Call **POST /blobs/{id}** with **op=transformationStarted**
   1. If the blob state is **TRANSFORMED**
      1. If the are no running importer containers for the blob, retrieve the profile specified in blob metadata: **GET /profiles/{id}**
      1. Dispatch importer containers according to the profile (`import.image`, `import.env`). The maximum number of containers to dispatch is specified by environment variable **IMPORTER_CONCURRENCY**
      1. Call **POST /blobs/{id}** with **op=transformationStarted**
   1. If the blob state is **ABORTED**
      1. Terminate any importer containers for the blob
1. Check status of dispatched containers periodically
   1. Terminate containers for which a health check fails.
   1. Raise an alert about the termination

***

## Environment variables
* AMQP_URL - Connection URL to AMQP (format: 'amqp://host:port')
* URL_API - API's URL to query blobs (example: 'http://127.0.0.1:3000')
* PORT_CNTRL - Port that controller should use (example: 3001)
* MONGODB_URI - Connection URI to mongo DB, uses collection *jobs* (example: mongodb://generalAdmin:ToDoChangeAdmin@127.0.0.1:27017/melinda-record-import-api)
* WORK_PEND - Frequency of checking pending jobs (example '10 seconds')
* WORK_TRANS - Frequency of checking transformed jobs (example '10 seconds')
* WORK_ABORT - Frequency of checking aborted jobs (example '10 seconds')
* IMPORTER_CONCURRENCY - How many importer containers can be running simultaneously 
* CROWD_USERNAME - Crowd username used for API requests 
* CROWD_PASS - Crowd password used for API requests 

### Frequencies
Jobs are run with [Agenda](https://www.npmjs.com/package/agenda) method _every_. You can specify frequencies in [human interval](https://github.com/agenda/human-interval)-format:
* '10 seconds'
* 'one minute';
* '1.5 minutes';
* '3 days and 4 hours'
* '3 days, 4 hours and 36 seconds'

### You can also
* set logs to stdout with DEBUG=true
* set default variables to all but *CROWD_USERNAME* and *CROWD_PASS* with USE_DEF=true (for development)