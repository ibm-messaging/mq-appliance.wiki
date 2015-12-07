This guide will show you how to create a High Availability Group consisting of
two IBM MQ Appliances and then create a High Availability queue manager.

# My Configuration
My two IBM MQ Appliances are named quirinus and romulus.

I use IPv4 addresses and use a class C private network for each HA interface.

The HA IP addresses for these appliances are as follows:

Interface | quirinus | romulus
--------- | -------- | -------
eth13     | 192.168.13.149 | 192.168.13.150
eth17     | 192.168.17.149 | 192.168.17.150
eth21     | 192.168.21.149 | 192.168.21.150

| Interface | quirinus       | romulus        |
|-----------|----------------|----------------|
| eth13     | 192.168.13.149 | 192.168.13.150 |
| eth17     | 192.168.17.149 | 192.168.15.150 |
| eth21     | 192.168.21.149 | 192.168.21.150 |

# Creating the HA Group
To create the HA Group, I ran the following command on romulus:

```
prepareha -s MySecret -a 192.168.13.149
```

The output produced was:

```
M2000(mqcli)# prepareha -s MySecret -a 192.168.13.149
Waiting up to 600 seconds for remote system to respond.
```

Before that command completed, I ran on quirinus:
```
crthagrp -s MySecret -a 192.168.13.150
```

The output produced was:

```
M2000(mqcli)# crthagrp -s MySecret -a 192.168.13.150
Creating high availability configuration on this appliance.
Creating high availability configuration on appliance 'romulus'.
This Appliance: Online
Appliance romulus: Online
```

The last two lines confirm that the HA group has been configured correctly
asboth appliances are Online.

# Creating the queue manager
To create an HA queue manager on quirinus I ran the following command:

```
crtmqm -fs 1 -p 1516 -sx HAQM1
```

The output produced was:

```
M2000(mqcli)# crtmqm -fs 1 -p 1516 -sx HAQM1
Please wait while 1024 MB file system is initialized for queue manager 'HAQM1'.
Creating high availability configuration on appliance 'romulus'.
Creating high availability configuration on this appliance.
IBM MQ Appliance queue manager created.
The queue manager is associated with installation 'MQAppliance'.
Creating or replacing default objects for queue manager 'HAQM1'.
Default objects statistics : 84 created. 0 replaced. 0 failed.
Completing setup.
Setup completed.
```

To check the status of the queue manager, which should be running on quirinus,
I ran the status command:
```
status HAQM1
```

The output produced was:

```
M2000(mqcli)# status HAQM1
QM(HAQM1)                                Status(Running)
CPU:                                     0.10%
Memory:                                  200MB
Queue manager file system:               92MB used, 1.0GB allocated [9%]
HA role:                                 Primary
HA status:                               Synchronization in progress
HA control:                              Enabled
HA preferred location:                   This appliance
Synchronization progress:                31.6%
Estimated synchronization time:          2015-12-07 20:16:16.266
```

It is not possible to demonstrate the queue manager moving to the other
appliance until this initial synchronization completes so I ran the
status command until the output was:

```
M2000(mqcli)# status HAQM1
QM(HAQM1)                                Status(Running)
CPU:                                     0.00%
Memory:                                  200MB
Queue manager file system:               92MB used, 1.0GB allocated [9%]
HA role:                                 Primary
HA status:                               Normal
HA control:                              Enabled
HA preferred location:                   This appliance
```

You will see that there is an "HA preferred location" attribute that is
currently set to "This appliance". This is because the HA queue manager was
created on this appliance. The simplest way to move the queue manager to the
other appliance is to run the sethapreferred command on that appliance.

To check the status of the queue manager on romulus, the other appliance in the HA group, I ran the status command on that appliance and the output was:

```
M2000(mqcli)# status HAQM1
QM(HAQM1)                                Status(Running elsewhere)
HA role:                                 Secondary
HA status:                               Normal
HA control:                              Enabled
HA preferred location:                   Other appliance
```

This is the expected output when the queue manager is running on the other
appliance.

Congratulations, you now have an HA queue manager.

To move the queue manager from quirinus to romulus, I ran the following
command on romulus:

```
sethapreferred HAQM1
```

The output produced was:

```
M2000(mqcli)# sethapreferred HAQM1
AMQ6586: The sethapreferred command succeeded.
```

After a few seconds I ran the status command on romulus and the output
produced was:

```
M2000(mqcli)# status HAQM1
QM(HAQM1)                                Status(Running)
CPU:                                     0.00%
Memory:                                  200MB
Queue manager file system:               92MB used, 1.0GB allocated [9%]
HA role:                                 Primary
HA status:                               Normal
HA control:                              Enabled
HA preferred location:                   This appliance
```

I then ran the status command on quirinus, where the queue manager was
orginally running and the output was:

```
M2000(mqcli)# status HAQM1
QM(HAQM1)                                Status(Running elsewhere)
HA role:                                 Secondary
HA status:                               Normal
HA control:                              Enabled
HA preferred location:                   Other appliance
```

You can see that the roles have been reversed.

You can run the sethapreferred command on quirinus to move the queue manager
back to how it was initially.
