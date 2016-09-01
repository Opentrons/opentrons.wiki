###Python Protocol API

###`Pipette(channels, min_vol, max_vol, axis)`
The `Pipette` object represents a given pipette used in a protocol.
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
The `containers` object represents a given container used in a protocol.
 * `type` predefined container type (see list of supported container types here)
```python
plate_7 = containers.96_pcr_flat('E3')
trash = containers.trough_12row('B2')
tube_rack = containers.tube_rack_2ml('C1')
```

### Make a transfer

To make a transfer call the `take` and `to` methods on the pipette and specify the locations and extra args.

`take(location, volume[, take_config])`:

* `location` location to take from 
* `volume` amount to take
* `take_config` settings to configure the taking strategy (allows you to optimize for your liquid)

`to(location, volume[, take_config])`:

* `location` location to take from 
* `volume` amount to take
* `to_config` settings to configure the taking strategy (allows you to optimize for your liquid)

```python
p1000.take(tube_rack['C1'], volume=600).to(plate_1['A5'])
```

Or

```python
take_config = {'new_tip': True, 'touchtip': True, 'tip-offset': 1, delay: 1}
to_config = {'blowout': True, 'touchtip': True}
p1000.take(tube_rack['C1'], volume=600, take_config).to(plate_1['A5'], to_config)
```

### Change tips
```python
p1000.replace_tip()
p1000.take(tube_rack['C1'], volume=600).to(plate_1['A5'])
```

### Distribute a mixture
```python
p1000.take(tube_rack['C1']).to([
    (plate_1['B6'], 300),
    (plate_1['C6'], 300),
    (plate_1['D6'], 300)
])
```

### Mix

```python
p200.take(standards['A12'], 100).mix(3)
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

p1000 = labware.Pipette(volume=1000,
    trash_container=trash,
    tip_racks=[p1000_rack, p1000_rack_2],
    tip_plunge=6, multi_channel=False,
    distribute_percentage=0.1,
    up_plunger_speed=500,
    extra_pull_volume=0,
    extra_pull_delay=200,
    points=[(1, 1), (5, 5), (7, 7), (10, 10)],
    axis="b",
    down_plunger_speed=300)

p200 = labware.Pipette(volume=200,
    trash_container=trash,
    tip_racks=[p200_rack, p200_rack2],
    tip_plunge=6, multi_channel=True,
    distribute_percentage=0.1,
    up_plunger_speed=500,
    extra_pull_volume=0,
    extra_pull_delay=200,
    points=[(1, 1), (5, 5), (7, 7), (10, 10)],
    axis="a",
    down_plunger_speed=300)


def wells(item):
    return wells_gen(item.rows, item.cols)

def wells_gen(rows, cols):
    for row in rows:
        for col in cols:
            yield string.ascii_uppercase[row] + str(col)


def run_protocol():
    dest_mapping = {0: 'A', 1: 'E'}
    for i, src in enumerate(wells(tube_rack)):
        for j in range(2):
            row, col = divmod((i + 1) * j, 12)
            dst = dest_mapping[row] + str(col)
            p1000.take(tube_rack[src], volume=600).to(plate_1[dst])

    for group in ['BCD', 'EFG']:
        for i in range(12):
            # distribute
            p1000.take(trough['A1']).to([(plate_1[row + str(i)], 300)
                                        for row in group])

    for group in ['ABCD', 'EFGH']:
        for cols in range(12):
            rows = list(group)
            last = rows.pop()
            for i, row in rows:
                p1000
                    .take(plate_1[row + str(i)], volume=300)
                    .to(plate_1[row[i + 1] + str(i)])
            p1000.take(plate_1[last + str(i)], volume=300).to(trash['A1'])
```


### Full example #2

```python
from opentrons_sdk import containers, labware

# Deck declarations
standards = containers.pcr_flat_96('D1')
p200_rack = labware.tiprack_200ul('B1')
trash = labware.point('B2')
trough = labware.trough_12row('C2')

# Head declarations
p200 = labware.Pipette(
    multi_channel=True,
    down_plunger_speed=300,
    extra_pull_delay=200,
    distribute_percentage=0.1,
    tip_racks=[p200_rack],
    volume=200,
    up_plunger_speed=500,
    trash_container=trash,
    extra_pull_volume=0,
    points=[(1, 1), (5, 5), (7, 7), (10, 10)],
    axis="a",
    tip_plunge=6)

# Operations
# Using iterators
for well in standards:
    p200.take(trough[0], 180).to(well) # use 0 instead of A1

p200.replace_tip() # in json it is encoded as a group
for well in standards[:-1]:
    # note that take() and mix() return a pipette object
    # which could allow for method calls to be chained
    # giving additional syntax sugar
    p200.take(well, 100).mix(3).replace_tip()
    p200.take(well, 20).to(next(well)).replace_tip()
# Last well. Don't transfer further. Only Mix.
p200.take(standards[-1], 100).mix(3)

# ##### OR #####
# Operations
# Using index
for i in range(1, 13):
    p200.take(trough['A1'], 180).to(standards['A' + str(i)])

p200.replace_tip()
for i in range(1, 12):
    p200.take(standards['A1'], 100).mix(3).replace_tip()
    p200.take(standards['A' + str(i)], 20).to(
        standards['A' + str(i + 1)]).replace_tip()
# Don't transfer further. Only Mix.
p200.take(standards['A12'], 100).mix(3)
```