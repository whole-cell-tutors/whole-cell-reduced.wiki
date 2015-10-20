Date: Oct 20, 2015

Participants: Dagmar (just Google), Chris, Pedro, James, Jonathan, Paulo, Denis, Kyle, Matthias, Yin, Frank, Martin

Location: Zoom

### TOPs

## Zoom:

Dagmar: do you have an android or apple phone? Zoom would work there… No :(` well, we should not use zoom then… still need a solution for this.
IRC for chats? or xmpp? YES

## Report: 
* Progress integrated model?
* Progress integrated toy model
  * Matthias has created a submodel containing just glycolysis (10% of all metabolism). 
  * Now he needs the other groups to create the submodels that correspond to the same proteins/genes included in this metabolic submodel.
  * That is very high up in the priority list for next time
  * Denis already working on this for translation and protein degradation
Then the transcription people should find out which transcripts need to be included from the data in the translations submodel
  * another problem is that the glycolysis submodel does not produce amino-acids and nucleotides, so we will have to include them in the model but just set them at some constant value (ideally their “average concentration”)
* Progress on metabolism model 
  * [cool documentation](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/Metabolism)
  * List of submodel identifiers is available at [this page](https://github.com/dagwa/wholecell-metabolism/blob/master/mkoenig/results/glycolysis/glycolysis.csv)

## Issues/open questions/Input requested
* SBO annotations (for SBGN)
  * Dagmar: What is the exact problem here?
  * Dagmar: What about the SBGN diagrams? Has anyone seen them? → the ones generated at the meeting
  * FTB: i didn’t
  * FTB: should use the SBO terms for SBGN PD from [the SBGN specification](http://precedings.nature.com/documents/3721/version/4/files/npre20113721-4.pdf)
  * Dagmar: Is the problem a mechanism to put the SBO terms into the SBML file in the first place? 
  * Answer: The problem was which SBO terms to use, and the ones from the SBGN PD specification are the right ones, as they will be needed for the visualization by Vanted later on. The spec describes which SBO terms to use for the glyphs, and the processes. 
* Initial conditions 

## Things we'd like to achieve next/for next TC -- 3rd November 2015. 
  * Get submodels that correspond to the same proteins/genes included in the metabolic toy model. Possibly already have some simulation of this too.
  * include SBO terms from SBGN specs.
  * FTB: Pedro and Chris might not make it November 3rd, might have to postpone by a week to have them in there. Jonathan wanted to know whether the meeting will be there at the same time, i guess it will be unless the time is changed :) 
  * Maybe we can do without Pedro and Chris next time? :x (as long as they reply mails, and join us in 4 weeks…)
  * Time: Australia people were complaining, but I still think this is a good time for most people. Alternative suggestions welcome though. 
 
* Q: Standard (which parts of the model should be simulated with  FBA and which with SSA)
  * Q rephrased: “How do the simulators know which method to use for each reaction?” 
  * Dagmar: If we have sed-ml scripts, they will say so with a KiSA id.  
  * The issue is when the model gets flattened then we don’t know which reactions are to be calculated in which way. Problem solved if the model is not flattened…
  * Some possible solutions:
    * Use the ‘groups’ package to lump reactions again in flattened model.  Still need solver to know that it needs to use groups, etc.
    * Use (new?) SBO terms to flag each individual reaction
    * Use annotations to flag each individual reaction, e.g. use KiSAO terms: 
    * FBA: http://www.biomodels.net/kisao/KISAO#KISAO_0000437
    * SSA: http://www.biomodels.net/kisao/KISAO#KISAO_0000029 (Gillespie)
    * Is there an ‘isSolvedBy’ verb in use, or the equivalent here?
    * Dagmar: Didn't find one. Will check with Mike again (not that we could use them inside SBML though… not a bio- or model qualifier)
    * Expand SED-ML itself to be able to refer to a subset of a model.  (Could be used in conjunction with the above)

    * Chris: Rule of thumb: Bounds implies FBA:  Write into some specification (the fba spec, presumably) that reactions without bounds are not to be solved by FBA.
(Basically, start expounding on how a ‘non-strict’ model is to be handled.)
    * Linear solver: http://lpsolve.sourceforge.net/5.5/free.htm 
    * Problem; no bounds after flattening, actually flatten does not remove bounds, so we should be fine (CJM)

## Further notes from people

Glycolysis extracted from metabolism: ~10% of metabolism
TODO: 

====
Where do amino acids come in? It is important for boundary conditions?
May use some average values.

====
@Paulo
ID for the port and for the species are the same

====
use “__c”
===
TODO all: include SBO terms from SBGN specs

====
initial conditions  should be set in SSA model:
to discuss later


===

General remark (Dagmar):
If anyone has an idea how to do Whole Cell 3 and where to find funding….
(Lucian): a multicellular model might be a nice challenge? (Pedro): we have a big enough challenge with the simplest cell already, not sure we could go multicellular. (Lucian): My thought was that the overall amount of complexity would be about the same: I wouldn’t use this particular whole cell model as one cell of a multicellular model.  But trying to encode a nice complicated multicellular model as SBML would be great for giving SBML a new concrete stress test to measure its upcoming packages against, much like this whole cell model has done.
