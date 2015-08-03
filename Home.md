#Welcome to the JACS wiki!

This wiki will contain the API documentation in addition to a deployment guide and also other technical documentation relating to JACS.

For now JACS only supports the Tables.features: list, batchPatch, batchInsert and batchDelete operations. 

You can read the documentation for these in the Maps Engine API:
  * [features list](https://developers.google.com/maps-engine/documentation/reference/v1/tables/features/list)
  * [batchPatch](https://developers.google.com/maps-engine/documentation/reference/v1/tables/features/batchPatch)
  * [batchInsert](https://developers.google.com/maps-engine/documentation/reference/v1/tables/features/batchInsert)
  * [batchDelete](https://developers.google.com/maps-engine/documentation/reference/v1/tables/features/batchDelete).

The [Feature Read Requests](https://developers.google.com/maps-engine/documentation/read) page is also good to read as it contains a lot of advice on how to form the query.

JACS also supports GeoJSON in the `intersects=` parameter.

For information on how to deploy JACS, please read [the Deployment guide](https://github.com/google/jacs/wiki/Deployment-guide).
