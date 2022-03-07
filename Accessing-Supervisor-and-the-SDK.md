Accessing Supervisor and the SDK

A number of endpoints are already included for communicating with the [SDK](https://github.com/maggie0002/balena-device-ui/blob/main/ui/src/api/SdkRequests.ts) and [Supervisor](https://github.com/maggie0002/balena-device-ui/blob/main/ui/src/api/SupervisorRequests.ts). Here is an example of using the `ping` endpoint on the Balena Supervisor:

```
import { supervisorRequests } from 'src/api/SupervisorRequests'

async function ping() {
  response.value = await supervisorRequests.ping()
  console.log(`Response from Supervisor is ${response.value.data}`)
  }
}
```


