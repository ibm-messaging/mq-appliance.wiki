This guide will show you how to create a queue manager on the MQ Appliance and then configure it for Disaster Recovery involving a second appliance.

# My Configuration
My two IBM MQ Appliances are named spartan and theseus.

I use IPv4 addresses and use a class C private network for each HA or DR interface, so for DR which uses the eth20 interface on each appliance I use the 192.168.20.0 network. The IP address of the eth20 interface of spartan is 192.168.20.151/24 and the IP address of the eth20 interface of theseus is 192.168.20.152/24.

# Creating the queue manager
To create a normal queue manager on spartan I ran the following commands:
```
mqcli
crtmqm -fs 1 -p 1515 QM1
```

The output produced was:
```
M2000# mqcli
M2000(mqcli)# crtmqm -fs 1 -p 1515 QM1
Please wait while 1024 MB file system is initialized for queue manager 'QM1'.
IBM MQ Appliance queue manager created.
The queue manager is associated with installation 'MQAppliance'.
Creating or replacing default objects for queue manager 'QM1'.
Default objects statistics : 84 created. 0 replaced. 0 failed.
Completing setup.
Setup completed.
```

To begin the process of turning this queue manager into a DR queue manager, I ran the following command on spartan:
```
crtdrprimary -m QM1 -r theseus -i 192.168.20.152 -p 2515
```

The output produced was:
```
M2000(mqcli)# crtdrprimary -m QM1 -r theseus -i 192.168.20.152 -p 2515
Queue manager QM1 is prepared for Disaster Recovery replication.
Now execute the following command on appliance theseus:
crtdrsecondary -m QM1 -s 1024 -l spartan -i 192.168.20.151 -p 2515
AMQ6586: The crtdrprimary command succeeded.
```

As directed, I then ran on the appliance theseus:
```
mqcli
crtdrsecondary -m QM1 -s 1024 -l spartan -i 192.168.20.151 -p 2515
```

The output produced was:
```
M2000# mqcli
M2000(mqcli)# crtdrsecondary -m QM1 -s 1024 -l spartan -i 192.168.20.151 -p 2515
AMQ6586: The crtdrsecondary command succeeded.
```

I then started the queue manager on spartan with the command:
```
strmqm QM1
```

The output produced was:
```
M2000(mqcli)# strmqm QM1
IBM MQ Appliance queue manager 'QM1' starting.
The queue manager is associated with installation 'MQAppliance'.
5 log records accessed on queue manager 'QM1' during the log replay phase.
Log replay for queue manager 'QM1' complete.
Transaction manager state recovered for queue manager 'QM1'.
IBM MQ Appliance queue manager 'QM1' started using V8.0.0.4.
```

I then checked the status of the queue manager on spartan to check that the initial synchronization has completed. I ran the command:
```
status QM1
```

The output produced was:
```
M2000(mqcli)# status QM1
QM(QM1)                                  Status(Running)
CPU:                                     0.00%
Memory:                                  200MB
Queue manager file system:               92MB used, 1.0GB allocated [9%]
DR role:                                 Primary
DR status:                               Normal
```

I checked the status on theseus and the output produced was:
```
M2000(mqcli)# status QM1
QM(QM1)                                  Status(Ended immediately)
DR role:                                 Secondary
DR status:                               Normal
```

This is the normal status for a DR queue manager so we can now simulate a disaster and bringing up the queue manager on theseus.

I could power off spartan but it is simpler to make QM1 secondary with the makedrsecondary command. On spartan I ran the commands:
```
endmqm QM1
makedrsecondary -m QM1
```

The output produced was:
```
M2000(mqcli)# endmqm QM1
Quiesce request accepted. The queue manager will stop when all outstanding work
is complete.
M2000(mqcli)# makedrsecondary -m QM1
AMQ6586: The makedrsecondary command succeeded.
```

Now that the queue manager has ended and been made secondary on spartan, we can make it primary on theseus and start it with the commands:
```
makedrprimary -m QM1
strmqm QM1
```

These are the same commands we would have used if spartan had been powered off or failed.

The output produced was:
```
M2000(mqcli)# makedrprimary -m QM1
AMQ6586: The makedrprimary command succeeded.
M2000(mqcli)# strmqm QM1
IBM MQ Appliance queue manager 'QM1' starting.
The queue manager is associated with installation 'MQAppliance'.
5 log records accessed on queue manager 'QM1' during the log replay phase.
Log replay for queue manager 'QM1' complete.
Transaction manager state recovered for queue manager 'QM1'.
IBM MQ Appliance queue manager 'QM1' started using V8.0.0.4.
```

The queue manager is now running on the recovery appliance, theseus.

To get it running back on spartan we follow the same pattern of ending it and making it secondary, then on spartan we make it primary and then start it.

Congratulations, you now have a DR queue manager.
