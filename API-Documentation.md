# API Documentation:

All API endpoints are guarded with Javascript Web Token (JWT). Therefore, In order to use API, you should provide token.

## Sensors

| Route | Http Verb | Post Body | Description |
| ------ | ------ | ------ | ------ |
|api/sensor/get/stimulus/:year/:month/:day?token= | `GET`  | Empty | Stimulus of related geriatric are sent for requested date   |
|api/sensor/get/stimulus/today?token= | `GET`  | Empty | Stimulus of related geriatric are sent for today|
|api/sensor/get/stimulus/last?token= | `GET`  | Empty | Last Stimulus of related geriatric are sent|
|api/sensor/add/location | `POST`  | _{name: 'name of location', geriatric_id: 'id of geriatric'}_ | Add new location |
|api/sensor/add/stimulus | `POST`  | _{sensor_location_id: 'sensor location id', geriatric_id: 'geriatric id'}_ | Add new stimulus |

