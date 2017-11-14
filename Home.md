# Welcome to the VirtualLab wiki! #

The VirtualLab project is an API for the generation and management
of virtual laboratories for teaching and research in networks. It allows the creation
of several virtual network devices (switches, routers, computers, etc), that can be connected
as required to simulate all kinds of real life situations. Besides, it is left
open for further extensions.

VirtualLab is completely based on open source software. It uses QEMU/KVM virtual machines to simulate independent machines,
and the standard linux bridge utilities to connect them. Switching utilities are provided using LISA (LInux Switching Appliance),
while routing comes from VyOs, a fork of the Vyatta project.

VirtualLab comes with a number of pre installed operating system templates that can be used to create guest machines for custom laboratories
or topologies, plus a set of ready-to-use preconfigured labs that illustrate the use and configuration of a virtual lab.

## Installation instructions ##
VirtualLab only runs under the Linux operating system. It depends on a number
of packages:
```bash


```



## Using a ready-to-use laboratory ##

## Creating your own laboratory ##
VirtualLab laboratories can be created directly using Python functions, or loading the topology from an specially formatted xml file. Differently from a
ready-to-use laboratory, all machines are created from template machines and contain no configuration besides the basic ones included by
default. Hence, custom laboratories are created from a network topology and, by hand, the user must include whatever configurations are necessary.

### Creating a topology from an XML file ###

#### XML syntax ####
The main structure of a topology XML is:
```xml
<network>
    <name>network_name</name>
    <guests>
        <clone>clone_tag</clone>
        <guest>guest_tag</guest>
    </guests>
    <links>
        <batch_link>batch_link_tag</batch_link>
        <link>link_tag</link>
    </links>
</network>
```

To avoid over complicating the previous XML example, which just shows the main structure, we now present each element in detail. We first show the structure of
each tag, and then list each element of the tag, making the relevant difference between *optional* or **required**.

##### Guests ####
Although *clones* goes first in the network XML, we start with *guest* as most of the guest tag elements
are required to understand how *clones* work.

The structure of a guest is:
```xml
<guest id=0 type="terminal">
    <name>guest</name>
    <template name="" id=""/>
    <nics>
        <number>2</number>
        <nic>nic_tag</nic>
    </nics>
</guest>
```
The different elements inside the guest tag are:
- *id*: A unique id that identifies the guest and can be used to obtain and manipulate the guest. It is optional, since, in case one does not include an id
for a given guest, the laboratory internally assigns one to each created guest. Trying to create a laboratory with two guest with the same id results in an error.
- **type**: A string determining the type of guest; it is required since it determines the templates
that can be used to create the guest. We include three types of guests, but leave the possibility
of extension open: `terminal` (basically, computers), `router` and `switch`.
- *name*: A unique name inside the laboratory that identifies the guest; as it is the case with the ids,
names are optional since, internally, the laboratory assigns a name to each unnamed guest. The default
name syntax is the default name for the type of guest + the id of the guest.
- **template**: A tag of its own, the template determines the base virtual machine from which the guest
will be generated. The template tag can contain the following elements:
  - *name*:
  - *id*:
  - *ram*:
  - *cores*: Defines the number of virtual cores
- *nics*: A list of tags itself. Can contain two different types of elements:
  - *nic*: Represents a single network interface card (NIC) associated with the guest. Each NIC is given
  a unique identification number (which is associated starting from zero in their orden of appearance).
  A nic tag can contain a number of properties:
    - *name*: The name of the network interface as it will be seen inside the guest. It can not
    collision with the name of another NIC inside the same guest. In case one is not provided,
    can be generated automatically, following this rule: default nic name (*eth*, but can be changed) + nic id.
    - *mac*: The MAC address associated with the network card, which must be unique not only on the
     laboratory, but also not collision with any on the host network. This way, although the user can
     generate and assign the MAC address by hand, it is recommended not to include this parameter
     and leave the laboratory assign a non collisional MAC address internally.
  - *number*: Defines as many network interface cards as the number inside the tag, with default
   name and MAC address.

#### Clones ####
A clone tag represents a number of equal guests which behave in the same way; this functionality can
be used, for example, to simulate a number of clients of an application, or DDoS attacks. We
leave this tag to provide greater flexibility when creating topologies without having to copy and
paste guests multiple times.

A clone tag structure is:
```xml
<clone start_id="0" copies="3" type="terminal">
    <name>machines</name>
    <template />
    <nics>
        <number>2</number>
    </nics>
</clone>
```
The clone tag elements are:
- *start_id*: The id from which to start identifying the clones. In case no
start_id is provided, the clones are numbered starting from zero.
- **copies**: Number of clones to generate.
- **type**: Type of guests to generate.
- **name**: The base name of the clones. Each clone is named using this base name
plus the id of the particular clone.

The rest of the elements coincide completely with those of *guest*. It is
important to remark that one can even use a *nic* tag with a given MAC address
in *clone* (as *clone* is a *guest* repeated n times), but it is highly not
recommended, as by defect that configuration would generate a MAC collision.
This way, it is recommended to create clones with a number of nics or specific
nics but only with a given name.

#### Links ####
Links are direct connections between two specific guests (emulating an ethernet
cable, for example). The XML structure of a link tag is:
```xml
<link>
    <endpoints>
        <endpoint>
            <link_guest id="" name="" />
            <link_nic id="" name="" />
        <endpoint>
    </endpoints>
    <settings></settings>
</link>
```
The defined elements are:
- **endpoints**: The container of the two endpoints of the link, each
represented by an *endpoint* tag. Creating a link with less or
more than two endpoints results in an error.
- **endpoint**: Contains the information to connect the link at one end:
  - **link_guest**: Id or name of the guest to connect.
  - **link_nic**: Id or name of the network card to connect to.
- *settings*: A link can have a number of physical properties:
  - *delay*: Sets the delay between the guests (the time it takes the data
  to move through the link):
    - *value*: Value in miliseconds of the delay.
    - *random_variation*: Sets a random variability to the delay value.
    - *correlation*: Makes the random_variation not completely random,
    but rather depend, to the given percentage, on the previous measured
    delay value.
    - *distribution*: Sets the given distribution to the delay; the distribution
    values come from the **iproute2** compilation and can be found in **/usr/lib/tc**.
    Note that using *distribution* alongside *correlation* can give
    unexpected results.
  - *loss*: Sets the rate of packet loss in the link:
    - *value*: The percentage probability of loss value.
    - *random_variation*: Adds a random variation of the given value to the loss probability.
  - *duplication*: Sets the probability of duplicating packets on the link.
  - *corruption*: Sets the probability of corrupting packets on the link. This corruption
  simply adds a single bit error of random offset to the selected packet.
  - *gap_reordering*: Sets the most simple type of packet reordering; it uses
  a fixed sequence of packets and reorder every Nth packet.
    - *packet*: Index of the packets that will be sent immediately. For example,
    3 makes the 3rd, 6th, 9th, ... packets to be sent immediately.
    - *delay*: Delay of the rest of the packets.
  - *reordering*: Sets a more random, so more realistic, kind of reordering.
  It causes a certain percentage of the packets on the link to get mis-ordered by
  selecting, randomly, some that will be sent immediately.
    - *delay*: Delay of the non selected packets.
    - *probability*: Probability a given packet is selected to be sent immediately.
    - *correlation*: Makes the probability of the next packet being selected
    to depend, to the given percentage, in the previous packet.
  - *bandwidth*: Sets a limit to the bandwidth of the link.
    - *speed*: Sets an equal limit to both uploading and downloading bandwidth.
    - *up*/*down*: Sets the bandwidth limit for upload/download. It is necessary
    to set both or the program ends with an error.

#### Batch links ####
Batch links are a utility included to simplify

### Creating a topology from Python ###



## Working with a virtual lab ##

### Initializing the laboratory ###

### Connecting to a guest ###

### Saving the laboratory state ###

### Destroying the laboratory ###

## Troubleshooting ##
There are a number of problems that can arise when manipulating the host machine, or creating a new laboratory.

### Rebooting the host machine ###
When rebooting the host machine, sometimes internet connection for both the host and all the guests can be lost. This is due to the bridge network setup
used to provide direct connection to some guest machines. Most issues are solved running the following bash instructions:

```bash
sudo brctl addbr br0
sudo brctl addif eno1
sudo sysctl -p /etc/sysctl.conf
```

Please note that **eno1** must be replaced for the name of the network interface used to connect to the internet, also usually named
**eth0**.

