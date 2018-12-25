For Watt programs (trainings), define a YAML file structure

‘’’yaml
Program11:
         Seq1:
              Duration: 180
              Watt: 110
         Seq2:
              Duration: 60
              Watt: 200
‘’’
## Watt set points

Define per set point duration in seconds.
The wattage values are absolute values, and during training, there can be applied an offset(+/-) wattage at any time
