Pre-built components for adding to a page are available [here](https://github.com/maggie0002/balena-device-ui/tree/main/ui/src/components).

To add a component, import the component and add `<component-name />` where you require the component. An example insert of a system-info component can be found [here](https://github.com/maggie0002/balena-device-ui/blob/main/ui/src/pages/SystemInfo.vue).

Supervisor and Balena SDK requests for interacting with the device are stored [here](https://github.com/maggie0002/balena-device-ui/tree/main/ui/src/api). These are utilised in the components but can be used directly too.