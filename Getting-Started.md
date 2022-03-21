More info to come shortly...

## Development

There are two primary was to develop the platform. 

First, the UI and ExpressJS backend have their own development environment. Navigate in to the `ui` or `expressjs` folders accordingly and run `yarn dev` to start each environment. For the UI, a window will open with the running UI. Remember, this will not be on the device so you will get a number of errors as it cannot communicate with the Supervisor or device hardware. But it is useful for most UI changes to a large number of the components. 

Second, you can develop on the device with hot reload, perfect for when your app interacts with the hardware:

* Rename docker-compose-dev.yml to docker-compose.yml (annoyingly Balena CLI doesn't allow specifying a docker-compose file)
* Push the build to your device via the Balena Cloud.
* Check the console of the device after the NFS container starts. You may need to run a modprobe on the host of the device, but the messages from the container will prompt you accordingly.
* Mount the folder on your local system. (If using a Mac, something like: mount_nfs balena.local:/nfs /directory/where/you/want/it/locally
* Open the UI from the device (visit balena.local)
* Open the new mounted folder on the Mac in Visual Studio Code or your editor of choice. Edit a file and watch the hot reload magic happening in the browser. Game changer for developing components that rely on WiFi, Supervisor, Balena SDK, peripherals like sensors etc. etc.