# Noah and Rundeck integration
Here are a couple examples for integrating rundeck and noah.

## Resource provider integration

Noah can act as a resource model provider to rundeck. The provider would generate rundeck resource.yaml from Noah "Hosts" and "Services" data.

![Noah basic](https://dl.dropbox.com/u/17016395/noah-rundeck-basic.png)

Additionally, "Applications" and "Configurations" data can made accessible as option model data.

## Resource and dispatch provider integration

Noah's ability to dispatch to HTTP agents makes it possible to act as a transport to invoke remote rundeck agents. Here a "dispatch provider" interacts with Noah to cause the callbacks to fire.

![Noah Dispatch](https://dl.dropbox.com/u/17016395/noah-rundeck-dispatch.png)

ACL Policy local to the remote rundecks can further confine the actions invoked from the Noah callbacks.