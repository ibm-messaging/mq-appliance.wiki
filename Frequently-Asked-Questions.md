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

* 2x40K5675 which are 10m Ethernet cables, suitable for connecting eth13 and eth17
* 1x95Y1634 which is a Direct Attach Copper (DAC) cable of 5m, suitable for connecting eth21
