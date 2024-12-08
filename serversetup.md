# Management Server 

The management server for OpenIot is a central component of your application. If the management server becomes unavailable, all parts of the application that rely on it, such as MQTT, will cease to function.

## Ensuring Server Availability
To address this critical dependency, it's essential to plan for the server's high availability before installation. Here's a recommended setup:

**1. High Availability (HA):**

* Deploy the management server as an HA application e.g. by using a Proxmox cluster.
* The cluster should consist of at least three redundant nodes.

**2. Geographic Distribution:**

* Place the three nodes in separate physical locations to enhance fault tolerance and resilience.

**3. Regular Backups:**

* Perform daily backups of the nodes to ensure data integrity and facilitate recovery in case of failure.

This setup provides a robust and reliable foundation for the management server, ensuring that your OpenIot application remains operational even in the event of hardware or network issue

.TBC. 