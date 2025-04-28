# Get token

**WARNING:** ICONA CLI only works with [the Comelit HUB](https://pro.comelitgroup.com/product/20003150). Serial Bridge is not supported.



## Comelit HUB

This is a CLI to interact with the new HUB. This model uses MQTT to update status on external systems.

### Basic usage
When using the tool, you can pass the host of the HUB. If you don't specify them, the CLI will try
to find it on your network automatically.

    comelit -h HUB_IP

You can query the system and ask to show the current configuration of the house by using one of the following
commands in conjunction to the parameter `--list`:

* rooms - prints the list of rooms in the house
* lights - prints the list of lights in the house
* shutters - prints out the list of shutters/blinds
* clima - prints out the list of thermostats/dehumidifiers in the house
* others - prints out the list of uncategorized (others) devices in the house

### Rooms
Rooms only support `list` action:

    comelit rooms --list

```text
GEN#PL#0 - root
GEN#PL#1 - Living room
GEN#PL#2 - Kitchen
GEN#PL#3 - Hallway
GEN#PL#4 - Room 1
GEN#PL#5 - Room 2
GEN#PL#6 - Bedroom
GEN#PL#7 - Bathroom 1
GEN#PL#8 - Bathroom 2
GEN#PL#9 - Terrace
```

### Lights

As with `rooms` you can get the list of the house lights by using the `lights` command:

    comelit lights --list

```text
DOM#LT#0 - Entrance spotlights (status ON)
DOM#LT#1 - Main entrance (status OFF)
DOM#LT#2 - Kitchen (status OFF)
DOM#LT#3 - Main living room (status OFF)
DOM#LT#4 - Spotlights living room (status OFF)
DOM#LT#5 - Bedroom left (status OFF)
DOM#LT#6 - Bedroom right (status OFF)
DOM#LT#7 - Bathroom 1 (status OFF)
DOM#LT#8 - Bathroom 2 (status OFF)
DOM#LT#9 - Terrace (status OFF)
```

Then, with the ID printed in the list, you can interact with the specific light and turn it on and off:

    comelit lights --toggle DOM#LT#3

The above command should toggle light with ID `DOM#LT#3` of the list.

### Shutters

Shutters work in the same way of lights. Use:

    comelit shutters --list

to get a list of shutters in the house. Then use:

    comelit shutters --toggle DOM#BL#0

to open/close the shutter with ID `DOM#BL#0` in the list

### Outlets devices

Outlets work in the same way of lights. Use:

    comelit outlets --list

to get a list of outlets in the house. Then use:

    comelit outlets --toggle DOM#LC#0

to turn on/off the outlet with ID `DOM#LC#0` in the list

### Thermostats and dehumidifiers

To get a list of thermostats in the house use the command 

     comelit clima --list

Then, to turn on and off a specific thermostat, use

    comelit clima --toggle DOM#CL#0

To change the temperature for a specific thermostat, use the `--temp` parameter:

    comelit clima --toggle DOM#CL#0 --temp 21.5

The above command will set the temperature of thermostat `DOM#CL#0` to 21.5 Celsius degrees.

To change the season for a specific thermostat, use the `--season` parameter:

    comelit clima --toggle DOM#CL#0 --season [summer|winter]

