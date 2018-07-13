# /api/nsilcm/v1/nsi
## How to instantiate a Network Slice:
* POST: Creates and instantiates a new NSI (based on one NST)

      curl -i -H "Content-Type:application/json" -X POST -d'{"nsiName": "_nsiName_", "nsiDescription": "_nsiDescription_", "nstId": "_nstID_"}' http://{base_url}:5998/api/nsilcm/v1/nsi

## How to request the informtion of a specific Network Slice Instantiation:
* GET: Retrieves the information of all NSI

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nsilcm/v1/nsi

# /api/nsilcm/v1/nsi/{nsiId}
## How to request the information of all Network Slice instatiations:
* GET: Retrieves the information of one specifici NSI seelcted by its nsiId

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nsilcm/v1/nsi/{nsiId}

# /api/nsilcm/v1/nsi/{nsiId}/terminate
* POST: Terminates a specific NSI selected by its nsiID

On the _terminateTime_ parameter use the following data format: 2019-04-11T10:55:30.560Z to define a date when the NSI will be terminated. Otherwhise, give a value of 0 to terminate the NSI in real time.

      curl -i -H "Content-Type:application/json" -X POST -d '{"terminateTime": "_time_"}' http://{base_url}:5998/api/nsilcm/v1/nsi/<nsiId>/terminate