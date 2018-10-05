The following snippets in python will demonstrate how to do basic analyses by combining the power of pycrunch client + CrunchCube library.

### pycrunch
`pycrunch` is a Crunch.io client for working with Crunch.io platform from Python. Please refer to its [GitHub page](https://github.com/Crunch-io/pycrunch), for setting it up.

### Connecting to Crunch.io
Once you have `pycrunch` and `cr.cube` installed, you can connect to Crunch.io:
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
cube = crtabs(dataset, variable_names)
```
This returns the `CrunchCube` representation of the CAT x CAT analysis, that you referenced with variable names. You can then request different analytic measurements from the obtained `cube` object:
```
cube.as_array()
cube.proportions(axis=2)
```
The cube supports basic console formatting for it's basic measure (which is unweighted counts). So when you print it, you get the nice formatted output:
```
print cube
```