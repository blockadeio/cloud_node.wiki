# GET /get-indicators

Get indicators is used by the Chrome Extension in order to build its database of known-bad signatures. 

## Curl

    $ curl -X GET "http://localhost:5000/get-indicators"

## Sample Response

    {
        "indicators": [
            "8c32e34aa474f279478d41357d7799eb", 
            "37ebc68d21b3f12cc2b4f1055eabb20e", 
            "ece4ddec111e1111d98c8b69638e3e18"
        ]
        "indicatorCount": 3,
        "success": true
    }

# POST /send-events

Send events is used by the Chrome Extension in order to send alerted events back to the analysts. 

## Curl

    $ curl -X POST "http://localhost:5000/send-events" \
    --data '{"events":[{"analysisTime":"2017-01-30T07:45:03.496Z","userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/55.0.2883.95 Safari/537.36","indicatorMatch":"test.blockade.io","metadata":{"frameId":0,"method":"GET","parentFrameId":-1,"requestId":"36572","tabId":735,"timeStamp":1485762303489.0251,"type":"image","url":"http://test.blockade.io/no-face.jpg?29957"},"hashMatch":"ece4ddec111e1111d98c8b69638e3e18"}]}' \
    -H "Content-Type: application/json"

# POST /admin/add-user

Add user is an admin-based API to add analysts to the cloud node for research submissions or administration.

## Curl
    $ curl -X POST "http://localhost:5000/admin/add-user" \
    --data '{"user_email": "info@blockade.io", "user_name": "Blockade", "user_role": "admin"}' \
    -H "Content-Type: application/json"

# POST /admin/add-indicators

Add indicators is an admin-based API to add indicators to the cloud node that are then sent to the Blockade installations.

## Curl

    $ curl -X POST "http://localhost:5000/admin/add-indicators" \
    --data '{"email": "info@blockade.io", "api_key": "foobar", "indicators": {["ece4ddec111e1111d98c8b69638e3e18"]}}' \
    -H "Content-Type: application/json"