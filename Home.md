1. Poll for blobs: **GET /blobs/**
   1. If the blob state is **PENDING_TRANSFORMATION**
      1. Retrieve the profile specified in blob metadata: **GET /profiles/{id}**
      1. Dispatch a transformer container according to the profile
      1. Call **POST /blobs/{id}** with **op=transformationStarted**
   1. If the blob state is **TRANSFORMED**
      1. If the are no running importer containers for the blob, retrieve the profile specified in blob metadata: **GET /profiles/{id}**
      1. Dispatch importer containers according to the profile. The maximum number of containers to dispatch is specified by environment variable **IMPORTER_CONCURRENCY**
      1. Call **POST /blobs/{id}** with **op=transformationStarted**
   1. If the blob state is **ABORTED**
      1. Terminate any importer containers for the blob
      1. Flush the blobs records from the queue
1. Check status of dispatched containers periodically
   1. Terminate containers that for which a health check fails. The period for checking container health is specified as seconds by environment variable **CONTAINER_CHECK_PERIOD**
   1. Raise an alert about the termination