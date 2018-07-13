## Instantiate a Network Slice:

      curl -i -H "Content-Type:application/json" -X POST -d'{"nsiName": "_nsiName_", "nsiDescription": "_nsiDescription_", "nstId": "_nstID_"}' http://{base_url}:5998/api/nsilcm/v1/nsi

## Request the informtion of a Network Slice Instantiation:

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nsilcm/v1/nsi

## Request the information of all Network Slice instatiations:
* GET: Retrieves the information of one specifici NSI seelcted by its nsiId

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nsilcm/v1/nsi/{nsiId}

## Terminate a Network Slice Instantiation:

      curl -i -H "Content-Type:application/json" -X POST -d '{"terminateTime": "_time_"}' http://{base_url}:5998/api/nsilcm/v1/nsi/<nsiId>/terminate

**ATTENTION!!**
The value given to the "_terminateTime_" parameter can have **TWO OPTIONS**:
1. To define a future date&time whe to terminate the instance, use the following data format **2019-04-11T10:55:30.560Z**.
2. To terminate the instance instantly, simply give a value of **0**.


