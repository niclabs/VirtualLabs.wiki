# Welcome to the VirtualLab wiki! #

The VirtualLab project is an API for the generation and management
of virtual laboratories for teaching and research in networks. It allows the creation
of several virtual network devices (switches, routers, computers, etc), that can be connected
as required to simulate all kinds of real life situations. Besides, it is left
open for further extensions.

VirtualLab is completely based on open source software. It uses QEMU/KVM virtual machines to simulate independent machines,
and the standard linux bridge utilities to connect them. Switching utilities are provided using LISA (LInux Switching Appliance),
while routing comes from VyOs, a fork of the Vyatta project. Most of the virtual machine creation and manipulation comes from libvirt and virsh calls.

VirtualLab comes with a number of pre installed operating system templates that can be used to create guest machines for custom laboratories
or topologies, plus a set of ready-to-use preconfigured labs that illustrate the use and configuration of a virtual lab.

## Installation instructions ##
VirtualLab only runs under the Linux operating system. It depends on a number
of packages:
```bash
sudo apt-get install qemu-kvm libvirt-bin bridge-utils qemu-utils
sudo apt-get install virt-manager
sudo apt-get install wondershaper
```
After the installation, the host machine must be rebooted.

For the Python modules, a **requirements** file is included, so that all necessary packages are easily installed:
```bash
pip install -r requirements.txt
```

## Creating a ready-to-use laboratory ##
Ready-to-use laboratories are saved in the host machine by name. To see the defined labs, call:
```python
virtualLabs.list_available_labs()
```

To create an instance of an available laboratory (for example, *lab1*):
```python
import virtualLabs.lab.laboratory as l
lab = l.Laboratory().load_laboratory("lab1")
```

One can use the Laboratory instance to manipulate the lab as required, procedures explained in [a following section](#working-with-a-virtual-lab).

## Creating your own laboratory ##
VirtualLab laboratories can be created from a simple Python command line:
```python
import virtualLabs.lab.laboratory as l
lab = l.Laboratory()
```

*lab* is an empty unnamed Laboratory instance with an empty unnamed topology; alternatively, a named laboratory instance can be created giving
the appropriate name to the constructor. **All laboratory names are constrained to a maximum length of 11 characters.**

Differently from a ready-to-use laboratory, this laboratory contains nothing except for its name. The topology of the laboratory must be created and appended
manually; all machines are created from template machines and contain no configuration besides the basic ones included by
default. Hence, custom laboratories are created from a network topology and, by hand, the user must include whatever configurations are necessary.

The laboratory topology can be created loading the topology from an specially formatted xml file or directly using Python functions.

### Creating a topology from an XML file ###
Once we have a Laboratory instance created, we can append it a topology created from an XML:
```python
lab.create_from_xml("my_lab","path/to/xml")
```

The *create_from_xml* method receives the name of the laboratory, and the path to the XML defining the topology. It is important to note
that, if *lab* was created with a name, loading a laboratory of a different name overrides the original one given.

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
- *template*: A tag of its own, the template determines the base virtual machine from which the guest
will be generated. When a guest is created without a template, it is assumed that it is created from
an existing machine; if no such machine exists, the program finishes with an error. The template tag can contain the following elements:
  - *name*: name of the template.
  - *id*: Id of the template.
  - *ram*: Defines the ram the guest will be assigned. Refer to [the technical information](#technical-information).
  - *cores*: Defines the number of virtual cores the guest will be assigned. Refer to [the technical information](#technical-information).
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
Batch links are a utility included to simplify the connection of cloned machines. Instead
of selection each cloned machine one by one, a batch link can be created, selecting
either a number of guests at a time, or a number of NICs of one guest. A
batch link can be thought of as a bunch of parallel ethernet cables to
connect. The XML structure of a batch link tag is:
```xml
<batch_link>
    <endpoints>
        <endpoint>
            <link_guests>
                <from id="" />
                <to id=""/>
            </link_guests>
            <link_nic id=""/>
        </endpoint>
        <endpoint>
            <link_guest id=""/>
            <link_nics>
                <from id="" />
                <to id="" />
            </link_nics>
        </endpoint>
    </endpoints>
</batch_link>
```

The defined elements are:
- **endpoints**: As it the case with the links, a batch link must have two endpoints,
or the program fails. Each endpoint is defined using a *endpoint* tag.
- **endpoint**: Contains the information of one endpoint of the links. The endpoints
can have two different structures:
  - Multiple guests: In this case, *endpoint* contains two tags: *link_nic*
  (the same as a normal link) and *link_guests*, which contains:
    - **from**: Starting id of the guests to connect.
    - **to**: Last guest to connect (inclusively).
  - Single guest: In this case, a single guest (with multiple nics) will
  be connected. It contains a single *link_guest* tag, and a *link_nics*
  tag, with:
    - **from**: Id of the first nic to be used for connection.
    - **to**: Id of the last nic.
- *settings*: Optional, exactly the same as *link*.

#### External links ####
External links are a variety of link that connect a given guest to the internet,
instead of to another guest. This is achieved using a bridged connection
on the host (which can have some undesired effects if one is not careful).
The external link tag is similar to the link tag, but with only one endpoint
(as the other is the host bridge that provides the connection):
```xml
<external_link>
    <endpoint>
        <link_guest />
        <link_nic />
    </endpoint>
```

Except for the name of the tag (*external_link* instead of *link*), all
the elements of an external link are those of a link.

### Creating a topology from Python ###
Instead of using a XML file to define the topology, one can do it directly via command line in Python. It is important to remember that
an empty laboratory instance can be unnamed, so to create a topology related to this laboratory, we first need to name it if a name was not
given when the instance was first created:
```python
lab.name_laboratory("lab_name")
```

Creating and manipulating a laboratory with no name is possible, but not recommended, as the name is used to distinguish resources between
labs on the same host. The Network class represents the topology. As the empty laboratory was already named, we can safely obtain the network and manipulate it:
```python
network = lab.get_topology()
```

Differently from using a XML file, here we will create each element (guest or link) by hand.

#### Creating a guest ####
To create a new guest, we need to provide the minimum information required, plus some optional parameters; the information is formatted as
a Python dictionary, and is a simple parallel to what we showed in the XML. An example of a guest dictionary is:
```python
guest_info = {
        'name': guest_name,
        'type': guest_type,
        'nics': [nic_dictionary, nic_dictionary, ...],
        'template': template_dictionary
}
```

As it was the case with the XML, the *template* parameter is optional; if no template is given, the machine is assumed to currently exist
on the host.
Once we have all the guest information in a dictionary, to create a new guest in our Laboratory *lab*:
```python
network = lab.get_topology()
network.create_guest(guest_info)
```
The *create_guest* method optionally receives the id that will be assigned to the new guest;
however, giving an occupied id overwrites the old guest, so it is recommended to create the
id automatically.

##### Defining NICs #####
A NIC is defined using a dictionary similar to the one we showed for the guest:
```python
nic_info = {
        'name': nic_name,
        'mac': mac_address
}
```
Both *name* and *mac* are optional parameters, as they are given default values when none is provided; moreover, it is highly recommended that the MACs are
generated automatically, as it prevents collisions.

##### Defining templates #####
A template is also defined as a dictionary:
```python
template_info = {
    'type': template_type,
    'name'/'id': template_identification,
    'ram': ram_value,
    'cpus': cpus_value
}
```
Of all template parameters, **ẗype** and **id**/**name** are mandatory, while the rest are configuration parameters which, in case none is provided, are simply
replaced by the installed value of each template.

#### Creating a link ####
A link is created indirectly when one calls the *connect_guest* method
of the Network class. The method receives the information about the two
endpoints that will be connected, and, optionally, the physical properties
of the link (the same settings shown in [the xml link tag](#links)). Both the
link settings and the endpoints are given as dictionaries:
```python
link_info = {
    'type': link_type,

    'endpoints' = [{'guest': {'id'/'name': endpoint_guest_id},
                    'nic': {'id'/'name': endpoint_nic_id}, ...],

    'settings' = {
        'loss': {'value': loss_value
                 'random_variation': loss_random
        },
        'delay: {'value': delay_value
                 'distribution': distribution_delay
        },
        ...
    }

}
```
All link settings information is optional, while the endpoints is mandatory.
A link can either have one or two endpoints (representing external and internal
links respectively), however, the *type* parameter must match the number of endpoints
or the link creation throws an error; by default, all links are created internal, so
it is only necessary to declare the type when creating an external link.

With the link dictionary at hand, we can connect two guests:
```python
network.connect_guests(link_info)
```

## Working with a virtual lab ##
Once we have a Laboratory instance with its topology ready, there are a number
of operations one can apply to the laboratory.

### Initializing the laboratory ###
Once one has a defined Laboratory instance, we need to initialize it,
as it is defined but turned off. To startup the laboratory:
```python
net = lab.get_topology()
net.turn_network_on()
```

### Connecting to a guest ###
As the guests are usually created without IP addresses, it is not possible to use SSH to control the machines a priori; rather, all machines come with a
VNC server installed (courtesy of libvirt). This way, we can connect to a machine named *machine* using:
```bash
virt-viewer machine
```
on the host console.

### Saving the laboratory state ###
If one desires to explicitly save the laboratory state, the information is saved in the available labs database. To save a laboratory:
```python
lab.save_laboratory()
```
After a laboratory is saved, it is left available for further uses, and can be closed.
```python
lab.exit_laboratory()
```

To access a saved laboratory:
```python
lab.load_laboratory(lab_name)
```

### Destroying the laboratory ###
Once the laboratory has been finished, to free resources one can destroy laboratory. Note that destroying a laboratory deletes the virtual machines, so all
configurations, otherwise saved separately, are lost. To destroy a laboratory:
```python
lab.destroy_laboratory()
```

### Unfinished laboratories ###
By default, if one destroys a laboratory without exiting it, its state is saved in the *current_labs* database, and left available to use in further sessions. This
laboratories are considered "unfinished", and can be loaded on an empty laboratory instance to continue working:
```python
lab.get_current_laboratory(unfinished_lab_name)
```

## Examples ##
We include two examples of virtual laboratories, one already installed and saved on the host machine, and other, created from scratch. In the first example, everything
comes preconfigured, and we only modify the network to see it adapt to the changes. On the other hand, the second example we will construct from scratch
and show how the machines are configured to fulfill the requirements.

### Using a pre-defined laboratory ###
To use a predefined laboratory, it is just a matter of creating an empty laboratory and loading a saved one:
```python
lab = Laboratory()
lab.load_laboratory(lab_name)
```
As everything comes preconfigured, we can readily use the laboratory with no configuration at all.

### Creating a laboratory from scratch ###
We will create a simple example: two hosts separated by a router must be able to ping each other. We will go through all steps required for the creation and use of
the laboratory.

#### Creating the topology ####
As the topology is simple, we can create it directly. We create an empty Laboratory, name it, and obtain the empty topology:
```python
lab = Laboratory()
lab.name_laboratory("simple_lab")
net = lab.get_topology()
```

We create the dictionaries that define the guests and links:
```python
guest1 = {
    'name':'pc1',
    'type': 'terminal',
    'template': {'name': 'template_os_debian'},
    'nics': [{}]
}

guest2 = {
    'name': 'pc2',
    'type': 'terminal',
    'template': {'name': 'template_os_debian'},
    'nics': [{}]
}

router = {
    'name': 'router',
    'type': 'router',
    'template': {'id': 0},
    'nics': [{},{}]
}

link1 = {
    'endpoints': [{'guest': {'name': 'pc1'}, 'nic': {'id': 0}},
                  {'guest': {'name': 'router'}, 'nic': {'id': 0}}]
}

link2 = {
    'endpoints': [{'guest': {'name': 'pc2'}, 'nic': {'id': 0}},
                  {'guest': {'name': 'router'}, 'nic': {'id': 1}}]
}
```

We create the guests and the links:
```python
net.create_guest(guest1)
net.create_guest(guest2)
net.create_guest(router)

net.create_link(link1)
net.create_link(link2)
```

To apply the changes and create machines and links:
```python
net.construct_topology()
```

To startup the network:
```python
net.turn_network_on()
```

### Configuring the guests ###
Once we have the network up and running, we must configure the guests to do what we desire (remember that templates come with no previous configuration).
We consider this step, the configuration, as the most important part of the laboratory exercise, since it emulates what it would be done in a physical laboratory.
In particular, if we connect to each guest and check the network interfaces, we can readily note that, although the interfaces are defined, there are no
IP addresses assigned to each interface.

The configuration must be done on each virtual machine, as is it were a physical machine. As an example, we will show how to configure (using static routes) the
machines so that they can communicate; note that each laboratory has different objectives and configurations, and that this commands are only valid for this
specific example.

This exercise is simple:
- Decide the ip addresses of each interface involved (one for each terminal, and two of the router).
- Statically configure the ip address chosen in each guest, first connecting to the guest, and then:
```bash
ip addr add address/mask dev interface
```
- Check the connection between each terminal and the router, then check the connection between the two terminals directly.
- You did probably note that the terminals can not ping each other D:
- Check the routing tables of each terminal. Note that there is no default route in neither terminal. Add it using:
```bash
ip route add default via router_address
```
- Try to ping the other terminal again and see it fail again :C.
- Go to the router and add the static routes to connect the two terminals:
```bash
ip route add network_address/mask via interface_address
```
- See how you can ping between the terminals :D

## Technical information ##
There are several technical aspects to the VirtualLab that do not concern the average user
but could interest those that desire to manipulate the virtual machines.

### About overcommitting CPU and RAM ###
The virtualLab is based on Qemu/KVM machines. KVM manages resources and virtualization, and
allows a number of ''impossible'' operations, such as creating virtual machines that use more resources
from the host that available, both in memory or cpus, although it is not recommended. It is also possible to have
a laboratory that uses more RAM or CPUS, adding all virtual machines, than available on the host.

This ability comes from the fact that KVM virtualizes the machines making them look, to the host, as
common Linux processes.

### Representation of the links between the guests ###
The links between the guests are modelled using Linux bridges (from the bridge-utils package), which act as a sort
of virtual switch; the bridges are created in the host, and therefore, appear when one uses one of the following commands:
```bash
ip addr
ifconfig
brctl show
```
The first two commands show all the network interfaces of the system, while the second shows specifically the bridges defined in the system, including
the interfaces connected to each bridge. KVM by default names the interfaces associated

The fact that bridges are used to model the links has two consequences:
- A link can connect more than two guests directly.
- Deleting the bridge disconnects the guests.

Finally, to connect two guests, their interfaces are both connected to the same bridge, and then IP addresses must be assigned.
Similarly, to disconnect guests from the network, it is just a matter of either detaching the interfaces from each guest (basically, erasing the NIC
itself) or deleting the bridge.

### About the names of the laboratories ###
We commented [previously](#creating-your-own-laboratory) that the laboratories' names were limited to 11 characters. This is due to:
- The fact that the name of the
laboratory is used to distinguish links of different labs functioning at the same time, so that the first link created in *laboratory1* is named *laboratory1_l0*,
while the first link of *laboratory2* is named *laboratory2_l0*; this way, we can have several laboratories functioning at the same time without interference.
- Linux bridges names have a limitation of 15 characters.

Finally, to be able to have more than 10 links per network, we require to leave 4 chars of the 15 available reserved (*'_lxx*), explaining the maximum of 11 chars
of the laboratories' names.

## Troubleshooting ##
There are a number of problems that can arise when manipulating the host machine, or creating a new laboratory.

### Rebooting the host machine ###
When rebooting the host machine, sometimes internet connection for both the host and all the guests can be lost. This is due to the bridge network setup
used to provide direct connection to some guest machines. Most issues are solved running the following bash instructions:

```bash
sudo brctl addbr br0
sudo brctl addif br0 eno1
sudo sysctl -p /etc/sysctl.conf
```

Please note that **eno1** must be replaced for the name of the network interface used to connect to the internet, also usually named
**eth0**.

