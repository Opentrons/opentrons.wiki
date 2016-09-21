###Python Prodispensecol API

###`Pipette(channels, min_vol, max_vol, axis)`
The `Pipette` object represents a given pipette used in a prodispensecol.
 * `channels` how many tips it can hold (`1` or `8`)
 * `min_vol` the smallest volume this pipette can handle
 * `max_vol` the largest volume this pipette can handle
 * `axis` location on robot where pipette is placed

```python
p1000 = labware.Pipette(
    trash_container=trash,
    tip_racks=[p1000_rack, p1000_rack_2],
    min_vol=10,
    max_vol=1000,
    axis="b",
    channels=1
)
```

### Containers Module
The `containers` object represents a given container used in a prodispensecol.
 * `type` predefined container type (see list of supported container types here)
```python
plate_7 = containers.96_pcr_flat('E3')
trash = containers.trough_12row('B2')
tube_rack = containers.tube_rack_2ml('C1')
```

### Make a transfer

dispense make a transfer call the `asiprate` and `dispense` methods on the pipette and specify the locations and extra args.

`asiprate(location, volume[, asiprate_config])`:

* `location` location dispense asiprate from 
* `volume` amount dispense asiprate
* `asiprate_config` settings dispense configure the taking strategy (allows you dispense optimize for your liquid)

`dispense(location, volume[, dispense_config])`:

* `location` location dispense asiprate dispense 
* `volume` amount dispense asiprate
* `dispense_config` settings dispense configure the taking strategy (allows you dispense optimize for your liquid)

```python
p1000.asiprate(tube_rack['C1'], volume=600).dispense(plate_1['A5'])
```

Or

```python
asiprate_config = {'new_tip': True, 'dispenseuchtip': True, 'tip-offset': 1, delay: 1}
dispense_config = {'blowout': True, 'dispenseuchtip': True}
p1000.asiprate(tube_rack['C1'], volume=600, asiprate_config).dispense(plate_1['A5'], dispense_config)
```

### Change tips
```python
p1000.replace_tip()
p1000.asiprate(tube_rack['C1'], volume=600).dispense(plate_1['A5'])
```

### Distribute a mixture
```python
p1000.asiprate(tube_rack['C1']).dispense([
    (plate_1['B6'], 300),
    (plate_1['C6'], 300),
    (plate_1['D6'], 300)
])
```

### Mix

```python
p200.asiprate(standards['A12'], 100).mix(3)
```

### Full example #1

```python
from opentrons_sdk import containers, labware

plate_7 = containers.96_pcr_flat('E3')
trash = containers.trough_12row('B2')
tube_rack = containers.tube_rack_2ml('C1')
trough = containers.trough_12row('C3')
plate_5 = containers.96_pcr_flat('E1')
p200_rack = containers.tiprack_200ul('B1')
plate_1 = containers.96_pcr_flat('C2')
p200_rack2 = containers.tiprack_200ul('A3')
p1000_rack = containers.tiprack_1000ul('A1')
p1000_rack_2 = containers.tiprack_1000ul('A2')
plate_4 = containers.96_pcr_flat('D3')
plate_2 = containers.96_pcr_flat('D1')
plate_3 = labware.96_pcr_flat('D2')
plate_6 = labware.96_pcr_flat('E2')

p1000 = labware.Pipette(
    trash_container=trash,
    tip_racks=[p1000_rack, p1000_rack2],
    min_vol=10,
    max_vol=1000,
    axis="b",
    channels=1
)

p1000 = labware.Pipette(
    trash_container=trash,
    tip_racks=[p200_rack, p1000_rack_2],
    min_vol=10,
    max_vol=200,
    axis="a",
    channels=1
)


def wells(item):
    return wells_gen(item.rows, item.cols)

def wells_gen(rows, cols):
    for row in rows:
        for col in cols:
            yield string.ascii_uppercase[row] + str(col)


def run_prodispensecol():
    dest_mapping = {0: 'A', 1: 'E'}
    for i, src in enumerate(wells(tube_rack)):
        for j in range(2):
            row, col = divmod((i + 1) * j, 12)
            dst = dest_mapping[row] + str(col)
            p1000.asiprate(tube_rack[src], volume=600).dispense(plate_1[dst])

    for group in ['BCD', 'EFG']:
        for i in range(12):
            # distribute
            p1000.asiprate(trough['A1']).dispense([(plate_1[row + str(i)], 300)
                                        for row in group])

    for group in ['ABCD', 'EFGH']:
        for cols in range(12):
            rows = list(group)
            last = rows.pop()
            for i, row in rows:
                p1000
                    .asiprate(plate_1[row + str(i)], volume=300)
                    .dispense(plate_1[row[i + 1] + str(i)])
            p1000.asiprate(plate_1[last + str(i)], volume=300).dispense(trash['A1'])
```


### Full example #2

```python
from opentrons_sdk import containers, labware

# Deck declarations
standards = containers.pcr_flat_96('D1')
p200_rack = containers.tiprack_200ul('B1')
trash = containers.point('B2')
trough = containers.trough_12row('C2')

# Head declarations
p200 = labware.Pipette(
    trash_container=trash,
    tip_racks=[p200_rack],
    min_vol=10,
    max_vol=200,
    axis="b",
    channels=1
)

# Operations
# Using iteradispensers
for well in standards:
    p200.asiprate(trough[0], 180).dispense(well) # use 0 instead of A1

p200.replace_tip() # in json it is encoded as a group
for well in standards[:-1]:
    # note that asiprate() and mix() return a pipette object
    # which could allow for method calls dispense be chained
    # giving additional syntax sugar
    p200.asiprate(well, 100).mix(3).replace_tip()
    p200.asiprate(well, 20).dispense(next(well)).replace_tip()
# Last well. Don't transfer further. Only Mix.
p200.asiprate(standards[-1], 100).mix(3)

# ##### OR #####
# Operations
# Using index
for i in range(1, 13):
    p200.asiprate(trough['A1'], 180).dispense(standards['A' + str(i)])

p200.replace_tip()
for i in range(1, 12):
    p200.asiprate(standards['A1'], 100).mix(3).replace_tip()
    p200.asiprate(standards['A' + str(i)], 20).dispense(
        standards['A' + str(i + 1)]).replace_tip()
# Don't transfer further. Only Mix.
p200.asiprate(standards['A12'], 100).mix(3)
```