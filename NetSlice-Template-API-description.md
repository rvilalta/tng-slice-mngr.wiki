## Create a new Network Slice Template
The following command allows you to create a Network SLice Template and define which Network Services will compose it by using their uuids.

      curl -i -H "Content-Type:application/json" -X POST -d'{"nstName":"_NSTName_", "nstVersion":"_versionNum_", "author":"_designerName_", "nstNsdIds":[{"nstNsdId":"_NSuuid_"},{"nstNsdId":"_NSuuid_"}]}' http://{base_url}:5998/api/nst/v1/descriptors

The following json structure shows the response of the previous curl command and what this module (tng-slice-mngr) returns to the portal with a status code equal to 201.

**EXAMPLE**

    curl -i -H "Content-Type:application/json" -X POST -d'{"nstName":"tango_NST", "nstVersion":"1.0", "author":"5gTango", "nstNsdIds":[{"nstNsdId":"6a01afdc-9d42-4bc9-866c-a8a3868fdf5e"}]}' http://{base_url}:5998/api/nst/v1/descriptors

    {
     "created_at": "2018-06-08T10:36:53.425+00:00",
     "md5": "5024cfde7637ab98f086ff51bd158bc9",
     "nstd": {
       "author": "5gTango",
       "name": "tango_NST",
       "notificationTypes": "",
       "nstNsdIds": [
         "6a01afdc-9d42-4bc9-866c-a8a3868fdf5e"
       ],
       "onboardingState": "ENABLED",
       "operationalState": "ENABLED",
       "usageState": "NOT_IN_USE",
       "userDefinedData": "",
       "vendor": "5gTango",
       "version": "1.0"
     },
     "signature": null,
     "status": "active",
     "updated_at": "2018-06-08T10:36:53.425+00:00",
     "username": null,
     "uuid": "096c26f9-6142-43d2-8521-57cea9e76c6c"
    }

## Request the information of all Network Slice Templates:
The following command allows you to get the latest information of all existing Network Slice Templates.

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nst/v1/descriptors

The response of this command is a list of json elements like the one returned on the instantiation operation with a status code equal to 200.

## Request the information of a Network Slice Template:
The following command allows you to get the latest information of a specific Network Slice Template selected with its "uuid - {nstId}".

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nst/v1/descriptors/{nstId}

The response of this command is a json element like the one returned on the instantiation operation with a status code equal to 200.

## Delete a Network Slice Template:
The following command allows you to terminate/delete the Network Slice Template by using its nstId (uuid).

      curl -X DELETE http://{base_url}:5998/api/nst/v1/descriptors/{nstId}

The response to this command should be empty with a status code equal to 204.


