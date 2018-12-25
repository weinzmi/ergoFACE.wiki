For each watt program (training), define a YAML structure,e.g.: Program 11

```Yaml
Program11:
         Seq1:
              Duration: 180
              Watt: 110
         Seq2:
              Duration: 60
              Watt: 200
         ...
```

watt programs can be found here:
https://github.com/weinzmi/ergoFACE/tree/prototype-concept/src/wattprograms

## Watt set points

Define per sequence, duration in seconds and watt.
The wattage values are absolute values, and during training, there can be applied an offset(+/-) wattage at any time to decrease or increase efforts.