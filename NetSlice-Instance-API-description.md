## Instantiate a Network Slice:
The following command allows you to launch an instantiation of a Network SLice Template (which contains might contain one or more Network Services inside).

      curl -i -H "Content-Type:application/json" -X POST -d'{"nsiName": "_nsiName_", "nsiDescription": "_nsiDescription_", "nstId": "_nstID_"}' http://{base_url}:5998/api/nsilcm/v1/nsi

The following json structure shows the response of the previous curl command and what this module (tng-slice-mngr) returns to the portal. As described in this [son-gkeeper](https://github.com/sonata-nfv/son-gkeeper/wiki/Requests-usage#create-request), it mgiht take some time to get the instantiation done (depending on the services inside the template).

      {
      "description": "Rubik_descriptor",
      "flavorId": "",
      "id": "deb3a1fc-2493-4d76-a65d-9ac129a213fb",
      "instantiateTime": "2018-05-11T14:16:10.773473",
      "name": "Rubik_name",
      "netServInstance_Uuid": [
        "dc8fafaf-6fab-4b4c-a6c7-a1fb5d4c2ce8"
      ],
      "nsiState": "INSTANTIATED",
      "nstId": "26c540a8-1e70-4242-beef-5e77dfa05a41",
      "nstInfoId": "",
      "sapInfo": "",
      "scaleTime": "",
      "terminateTime": "",
      "updateTime": "",
      "vendor": "5gTango"
    }

## Request the information of all Network Slice instatiations:

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nsilcm/v1/nsi

## Request the information of a Network Slice Instantiation:

      curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET http://{base_url}:5998/api/nsilcm/v1/nsi/{nsiId}

## Terminate a Network Slice Instantiation:

      curl -i -H "Content-Type:application/json" -X POST -d '{"terminateTime": "_time_"}' http://{base_url}:5998/api/nsilcm/v1/nsi/<nsiId>/terminate

**ATTENTION!!**
The value given to the "_terminateTime_" parameter can have **TWO OPTIONS**:
1. To define a future date&time whe to terminate the instance, use the following data format **2019-04-11T10:55:30.560Z**.

     _curl -i -H "Content-Type:application/json" -X POST -d '{"terminateTime": "2019-04-11T10:55:30.560Z"}' http://{base_url}:5998/api/nsilcm/v1/nsi/deb3a1fc-2493-4d76-a65d-9ac129a213fb/terminate_

2. To terminate the instance instantly, simply give a value of **0**.

    _curl -i -H "Content-Type:application/json" -X POST -d '{"terminateTime": "0"}' http://{base_url}:5998/api/nsilcm/v1/nsi/deb3a1fc-2493-4d76-a65d-9ac129a213fb/terminate_