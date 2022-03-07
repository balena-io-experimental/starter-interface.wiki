On first load of the app the ExpressJS backend will check to see if you have internet connectivity by trying to contact to `google.com`. You can get the results of this check with the following code:

```
import { internetConnectivity } from '../api/SystemRequests'

if (internetConnectivity.status) {
  console.log('you have internet')
} else if (internetConnectivity.status === false) {
  console.log('you DO NOT have internet')
} else if (internetConnectivity.status === undefined) {
  console.log(
    "The very first internet check at launch hasn't completed yet."
  )
}
```

If you need to do another internet check at some point after the app has loaded, you can use the following code: 

```
import { system } from 'src/api/SystemRequests'

const internetStatus = system
  .checkInternetConnection()
  .catch(function (error) {
    console.log('Failed fetching internet status.')
    console.log(error)
  }) // Returns true for connected, false for not connected.
```

After calling the above endpoint, you can use `internetConnectivity.status` to fetch the new status and anything relying on that status will be updated accordingly. 