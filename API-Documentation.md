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

## Geriatrics

| Route | Http Verb | Post Body | Description |
| ------ | ------ | ------ | ------ |
|api/geriatric/add | `POST`  | _{name: 'name of geriatric', surname: 'surname of geriatric, gsm: 'gsm of geriatric '}_ | Add new geriatric |
|api/geriatric/update/telegram/chat_id | `PUT`  | _{telegram_chat_id: 'telegram chat id', public_key: 'public key of geriatric'}_ | Update telegram chat id so that relative can learn situation via telegram |

## Relatives

| Route | Http Verb | Post Body | Description |
| ------ | ------ | ------ | ------ |
|api/relative/add | `POST`  | _{name:'',surname:'',gsm:'',email:'',geriatric_id:''}_ | Add new relative|
|api/relative/get/relative/ | `GET`  | _{email:''}_ | Get Relative Information|
|api/relative/login_control/ | `POST`  | _{email:'',password:''}_ | Check User Authentication|

