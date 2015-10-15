## Submodules
Please follow the links below to get to the documentation for each submodule:
* [Transcription / RNA Decay](https://github.com/whole-cell-tutors/whole-cell-reduced/wiki/Transcription_RNADecay)
* [Metabolism](https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/Metabolism/README.md)
* [tRNAAminoacylation / MacromolecularComplexation](https://github.com/whole-cell-tutors/whole-cell-reduced/wiki/tRNAAminoacylation----MacromolecularComplexation)
* [protein translocation](https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/ProteinTranslocation/README.md) 

## What did we do? 

### Day I: Getting the biology right / integration

We have gone forward with coding Jonathan Karr's proposal for a reduced model, as described in the documents he had shared through Google drive. We decided that in the reduced model there is no point in separating the modules that are run with the Gillespie SSA (everything except metabolism), so these will be one big module, and metabolism will be the other. 

Within the Metabolism/integration group, discussions evolved around a good integration scheme (both for the integration of two modules [SSA -- Metabolism] and for the integration of the 8 submodules that were part of the SSA bit). 

Within the everything-else group we spent some time deciding what should be the kinetic rate-laws for each of the reaction types. The summary of this is in a [Google doc](https://docs.google.com/document/d/1grL-bWgBCB-ClEynaPf30o72XefrWyZwJN-TXorJR3c/edit?usp=sharing).
Then we split ourselves in four groups and were creating code that produces the SBML for each of the 8 modules. 

The integration+metabolism group has been working on a scheme to update each of the submodels (metabolism and the rest).

### Day 2: Finalising submodules and integration schemes
 
We finished the SBML for the Metabolism module and for the 8 submodules. We did not manage to integrate SSA with Metabolism, but almost managed to merge the 8 submodules of the SSA part. No testing has been done so far. 

### COMBINE days
The SSA model is now merged. It has on the order of 5000 reactions and we are reasonably confident it will run. libSBML has been used to validate the SSA model (success). 

## Whole Cell II -- Participants 
![Participants of Whole Cell 2 (Photo: Pedro Mendes, CC-BY)](https://e46ace00-a-62cb3a1a-s-sites.googlegroups.com/site/vwwholecellsummerschool/participants-whole-cell-ii/DSC_9030.JPG?attachauth=ANoY7crImyL8dj-kug3uVxpOWCPqSYWwlc5Yl0rw1eJBwYxnQ5DSHbXZ-M6xBBALQ5hfZglnlnD3S6lbkY47j74kpKMwlM9qbvsHem3E6QXQ3iv55LsfWQ1Ivn3McaBM6xdmPkFXf0HA4wVf9ssYUkx-h9hlQF2MnG7Rx-e--Xl9uvqOLbB7_lG9LUq-PcMcsaIHgujxBOY3D3Ki4F3MvW05E_bU5rT9twqtkL-NZg3SpNwK-GpsLfW801SZQQaF2gI7xbxwfaoF&attredirects=0) 
Photo: Pedro Mendes, 2015, CC-BY