Date: Nov 17, 2015

Participants: Jonathan, Pedro, Ilya, Chris, Denis, Yin Hoon

Location: Hangout

### Report

Dagmar: 
* the initial SBGN maps for the generic reactions are [on github now](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/VisualisationGenericReactions) (done by Tobias and Vasundra)

Ilya:
* uploaded toy model to github
* possible simplification of integration scheme: SBML comp specification actually permits replacement of parameter by reaction (p. 3.6.5): 
> “The sole exception to this rule for Core elements is that Parameter objects may be replaced by an element with mathematical meaning: a Compartment, Reaction, Species. or SpeciesReference in Core, or any class defined as having mathematical meaning in a package definition.”. 
* I think this will significantly decrease number of elements on the top level: we don’t need dummy reactions and assignments for each dummy reaction.
* However this won’t work in BioUML or iBiosim at the moment (but can be implemented while we wait for toy model).

### Goals for next time

It was decided that the most important thing right now is to have someone work out the metabolism “toy” model. This is a submodel that contains only a small set of reactions (eg glycolysis). The “rest of the cell” group (Pedro’s side) needs a list of the proteins. With that list we can then produce a corresponding toy model. Until that list of proteins is generated there is nothing we can do.

We all agreed that it is better to have something to discuss in the next meeting. Because of this, if it needs to be in 3 weeks instead of 2 then that should be fine - as long as long as there is progress on the work!.

Chris will get in touch with Mathias and Frank to see who can work out the metabolism “toy” model, which is a blocker at this moment.
