# Loic's thoughts and questions on the OS command line interface

## What the CLI should do

1. Set the user up

* Register
* Authenticate
* 

1. Assist to construct the mapping

- Validate a model 
- Validate the data

The simplest way to do this is to let the user write his/her own `datapackage.json`. And just go over it for the validation. But it could also be helpful to take him/her by the hand. How to do that is still up in the air.


## What the CLI could look like

If I were to write the help page *docopt* style, this is what it could look like

## Metaphysical questions going on in my head

### The problem of iterations

One thing I stumbled upon whilst uploading the Mexican Federal budget is the problem of iteration. You have your dataset. Map it. Feel unsatisfied. Map it again. This raises the issue of do we just overwrite the `datapackage.json` or do we want to introduce versionning. Aaahhhhh! KISS? 

### Why 'goodtables'

I would like to understand the rationale for doing detailed / low-level validation of CSV files. Obviously you want to give the user as much feedback as possible. But doing it row by row seems to set a limit on the number of rows that can be put through the pipeline. This 

## Technical 
