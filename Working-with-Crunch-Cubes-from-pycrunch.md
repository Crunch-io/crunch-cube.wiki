## pycrunch
`pycrunch` is a Crunch.io client for working with Crunch.io platform from Python. Please refer to its [GitHub page](https://github.com/Crunch-io/pycrunch), for setting it up.

## Connecting to Crunch.io
Once you have pycrunch installed, you can connect to Crunch.io:
```
import pycrunch as pc
site = pc.connect('username@crunch.io', '****', 'https://alpha.crunch.io/api/')
```
and access different datasets:
```
ds_name = 'ECONOMIST - 20171125 Draft'
dataset = site.datasets.by('name')[ds_name].entity
```
Once you have a dataset handy, you can create analyses, by combining variable names:
```
variable_names = [
    'Direction of country',
    'Friend or enemy',
]
```