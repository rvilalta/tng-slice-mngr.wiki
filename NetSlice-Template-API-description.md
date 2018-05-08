# /api/nst/v1/descriptors

* POST : Creates a new NST

      curl -i -H "Content-Type:application/json" -X POST -d'{"nstName":"_NSTName_", "nstVersion":_versionNum_, "nstDesigner":"_designerName_", "nstNsdIds":[{"nstNsdId":"_NSuuid_"},{"nstNsdId":"_NSuuid_"}]}' http://{base_url}:5998/api/nst/v1/descriptors

* GET: Retrieves the ifformation of all the NSTs created

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nst/v1/descriptors


# /api/nst/v1/descriptors/{nstId}
* GET: Retrieves the information of a specific NST selected by its nstId (uuid)

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nst/v1/descriptors/{nstId}

* DELETE: Deletes a specific NST selected by its nstId (uuid)

      curl -X DELETE http://pre-int-sp-ath.5gtango.eu:5998/api/nst/v1/descriptors/{nstId}