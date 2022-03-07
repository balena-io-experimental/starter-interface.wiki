## Accessing Supervisor and the SDK

A number of endpoints are already included for communicating with the [SDK](https://github.com/maggie0002/balena-device-ui/blob/main/ui/src/api/SdkRequests.ts) and [Supervisor](https://github.com/maggie0002/balena-device-ui/blob/main/ui/src/api/SupervisorRequests.ts). Here is an example of using the `ping` endpoint on the Balena Supervisor:

```
import { supervisorRequests } from 'src/api/SupervisorRequests'

async function ping() {
  response.value = await supervisorRequests.ping()
  console.log(`Response from Supervisor is ${response.value.data}`)
  }
}
```

## Accessing system info

There is also the ability to get local system information provided by the [SystemInfo package](https://systeminformation.io). This example gets CPU information and is provided in JSON format:

```
import { expressApi } from 'boot/axios'

expressApi
  .post('/v1/system/systeminfo', { cmd: 'c' })
    .then((res) => {
    console.log(res)
  })
  .catch(function (error) {
    console.log(error)
  })
```

A list of the available calls and the code to pass to use them (i.e. in the example above we used `c` for cpu) is available [here](https://github.com/maggie0002/balena-device-ui/blob/7baaadb3d5a43be5ad341bf59c798f5dbafa3307/ui/src/components/tools/SystemInfo.vue#L36).
