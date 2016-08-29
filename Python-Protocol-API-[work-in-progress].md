###Python Protocol API
This document describes a set of python objects and commands for creating a protocol to be run on an OpenTrons liquid handler.
Here is an example a protocol that moves a small amount of liquid from one well to another
```python
p200 = Pipette(channels=1, min_vol=10, max_vol=200)
p1000 = Pipette(channels=1, min_vol=100, max_vol=1000)

tips = Container('tiprack.p200')
trash = Container('point.trash')
my_plate = Container('microplate.96well')

protocol = Protocol()

protocol.add_tool(axis='A', instrument=p200)
protocol.add_tool(axis='B', instrument=p1000)

protocol.add_container(slot='A1', container=tips)
protocol.add_container(slot='C3', container=trash)
protocol.add_container(slot='B1', container=my_plate)

with protocol.activate(p200):
    protocol.transfer(start=my_plate['A1'], end=my_plate['A2'], ul=100)
    protocol.transfer(start=my_plate['A2'], end=my_plate['A3'], ul=50)
```

###`Pipette(channels, min_vol, max_vol)`
The `Pipette` object represents a given pipette used in a protocol.
 * `channels` how many tips it can hold (`1` or `8`)
 * `min_vol` the smallest volume this pipette can handle
 * `max_vol` the largest volume this pipette can handle
```python
p200 = Pipette(channels=1, min_vol=10, max_vol=200)
p1000 = Pipette(channels=1, min_vol=100, max_vol=1000)
```
###`Container(type)`
The `Container` object represents a given container used in a protocol.
 * `type` predefined container type (see list of supported container types here)
```python
tips = Container('tiprack.p200')
trash = Container('point.trash')
my_plate = Container('microplate.96well')
```
###`Protocol()`
The `Protocol` object represents your scientific experiment. The first step is to create an instance of the `Protocol` object, only one instance is needed.
```python
protocol = Protocol()
```
Your instance of `Protocol` has commands for designing the experiment.
####`protocol.add_instrument(axis, instrument)`

 * `axis` either `A` or `B`
 * `tool` object representing your pipette (see `Pipette` above)

These instances of `Pipette` can then be added to the protocol with `.add_instrument()`
```python
protocol.add_tool(axis='A', instrument=p200) # p200 is a Pipette created above
protocol.add_tool(axis='B', instrument=p1000)
```

####`protocol.add_container(slot, container)`
Adds a container to be used in the protocol, container must be present on the deck where the protocol is being run. These include well plates, tipracks, tube racks, etc.

 * `slot` deck location of this container
 * `container` object representing your container (see `Container` above)

```python
protocol.add_container(slot='A1', container=tips) # tips is a Container created above
protocol.add_container(slot='C3', container=trash)
protocol.add_container(slot='B1', container=my_plate)
```
####`protocol.activate(instrument)` and `.deactivate(instrument=)`
Takes a given pipette, and assigns all following commands to it. This allows you to assign groups of commands to different pipettes. The `.deactivate()` method is required before activating a different instrument.
```python
protocol.activate(instrument=p1000)
# everything here will use the p1000
protocol.transfer(... )
protocol.deactivate(instrument=p1000)

protocol.activate(instrument=p200)
# everything here will use the p200
protocol.transfer(... )
protocol.deactivate(instrument=p200)

# you can optionally use python's with statement
# so you don't have to call .deactivate()
with protocol.activate(instrument=p1000):
    # p1000 is used here
    protocol.transfer(... )
    with protocol.activate(instrument=p200):
        # p200 is used here
        protocol.transfer(... )
    # p1000 is used here again
    protocol.transfer(... )
```
####`protocol.transfer(start, end, ul)`
This command takes the currently activated pipette, and moves the specified amount of liquid from a `start` location to an `end` location.
 * `start` the well to aspirate liquid from
 * `end` the well to dispense liquid into

The `Container` objects are an ordered dictionary of wells, named by their row and column. So to access well `C5` of the 96 well plate created above, use `my_plate['C4']`.
```python
with protocol.activate(p200):
    protocol.transfer(start=my_plate['A1'], end=my_plate['A2'], ul=100)
    protocol.transfer(start=my_plate['A2'], end=my_plate['A3'], ul=50)
```

####`protocol.transfer(start, end, ul, start_config, end_config)`
Transfer commands can take two optional arguments for further setting up the robot's movements. These ordered dictionaries are applied to the `start` and `end` wells independently, allowing the robot to behave differently for each.
 * `start_config` an ordered dictionary of optional parameters
     * `new_tip` option to use an unused clean tip for this transfer
         * default is `true`
     * `blowout` option to push the plunger an extra amount, dispensing any leftover liquids
         * default is `false`
     * `touchtip` option to touch the sides of a well after the command finishes, removing droplets left on the tip
         * default is `false`
     * `tip-offset` distance to halt the Z-axis above the well's bottom
         * default is `0`

```python
with protocol.activate(p200):
    s_config = {
        'new_tip' : true,
        'touchtip' : true,
        'tip-offset' : 1
    }
    e_config = {
        'blowout' : true,
        'tip-offset' : 5
    }
    protocol.transfer(start=my_plate['A3'], end=my_plate['A4'], ul=20, start_config=s_config, end_config=e_config)
```