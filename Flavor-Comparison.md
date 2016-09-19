```python
###Flavor 1

protocol.transfer('C2:A2', 'D4:A2', ul=180, tool='p200')

protocol.distribute('C2:A1', [('D4:F5', 55), ('D6:F7', 40)], tool='p200')

start_config = {
    'pre': {
      'speed': 100
      },
    'during' : {
      'delay': 1
      },
    'post': {
      'touch_tip' : True,
      'blowout': True
      }
    }

protocol.transfer('C2:A1', 'D4:A2', ul=180, tool='p200', start_config=start_config, end_config=end_config)
___
Flavor 2

p200.aspirate(ul=100, 'A1:B2').dispense('A1:B3')

p200.aspirate('A1:B2').dispense([('A1:B3', 35), ('A2:B4', 60)])

p200.speed(200)
p200.aspirate(ul=100, 'A1:B2').delay(2).touch_tip()
p200.dispense('A1:B3').blowout()```