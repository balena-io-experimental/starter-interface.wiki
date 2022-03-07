The Wi-Fi component is maintained on a [different repository](https://github.com/maggie0002/balena-py-wifi-connect). It is a backend for interacting with the Wi-Fi chip on devices, allowing searching for nearby connections, connecting to a network and disconnecting. It is integrated into this project by default but can be removed by deleting it from the docker-compose.yml file.

<img width="569" alt="Screenshot 2021-11-15 at 10 03 50" src="https://user-images.githubusercontent.com/64841595/141763447-534ddcd6-5939-4f14-970e-ccf8b7a106c6.png">

To use it, simply insert the component where you want it on your interface: `<wifi-connect />`. There is an [example included](https://github.com/maggie0002/balena-device-ui/blob/main/ui/src/pages/Networking.vue) in this project.