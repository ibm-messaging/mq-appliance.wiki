This page contains some frequently asked questions concerning the IBM MQ Appliance, with answers.

# High Availability (HA)

## Cabling

### Question
What are the options for cabling the High Availability interfaces on the IBM MQ Appliance?

### Answer
In order to use the High Availability support of the IBM MQ Appliance, it is necessary to connect three interfaces of a pair of appliances that will form an HA Group:

1. eth13
2. eth17
3. eth21

We have started shipping network cables suitable for these interfaces with the appliance to allow a default HA configuration to be set up immediately, but other cables can be used if appropriate for your network environment.

The network cables included with the appliance are:

* 2x IBM P/N 40K5675 or FRU P/N 40K8979 which are 10m Ethernet CAT5e cables with RJ45 connectors, suitable for connecting eth13 and eth17
* 1x IBM P/N 95Y1634 or FRU P/N 90Y9432 which is a 5m Direct Attach Copper (DAC) 10GbE cable with SFP+ connectors, suitable for connecting eth21

These cables should allow you to connect two appliances that are in adjacent racks.

If possible, it is recommended that all three interfaces are directly connected, so eth13 of one appliance is directly connected with a single cable to eth13 of the other appliance, and similarly for the other interface. If it is necessary to include switches then independent switches should be used for the three interfaces so there is no single point of failure that will affect more than one interface.
