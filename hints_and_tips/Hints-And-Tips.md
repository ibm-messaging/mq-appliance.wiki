This page contains various general hints and tips about the IBM MQ Appliance.

# NTP

It is recommended that you configure an NTP server when you set up an IBM
MQ Appliance, and strongly recommended if you are going to connect two
appliances together for Disaster Recovery (DR) or High Availability (HA).

# Generating the Client Channel Definition Table

Beginning with the 8.0.0.4 firmware, it is necessary to run a command to generate the Client Channel
Definition Table for a queue manager. The command is:

```
rcrmqobj -m <your queue manager name> -t clchltab
```
This command will generate a file named ```<queue manager name>```_AMQCLCHL.TAB in the mqbackup: location.