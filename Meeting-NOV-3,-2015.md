Date: Nov 3, 2015
Participants: Dagmar, Frank, Ilya, Kyle, Denis, Leandro, Jonathan, Yin Hoon
Hangout link: https://hangouts.google.com/call/f5zpyrs7zvstbsfkbmlve64tsya 

Last meeting: https://docs.google.com/document/d/1B-skq7q7sSJi4vRhCxPzKAlY0bZPC3q2RxIuOCtUcfo/edit 

Next meeting: Nov 17, 2015

Updates

Ilya
imported Leandros model & ran it
Question is if the results are good, Leandro wanted to check it
finalised toy model 

Link to Matthias toy model: https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/Metabolism 


Denis
Script to generate subset model for translation
still working on protein decay subset generator
Q: Needs examples of SBO annotation in order to prepare conversion to SBGN
Frank has some code from Metabolism group (using libSBML API), could also be done with COPASI
Example for SBO: https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/Metabolism/full_model/Metabolism_matrices_annotated_08_L3V1.xml 

Frank
pointed us to the code that generates the history for the SBML Models: https://github.com/dagwa/wholecell-metabolism/blob/master/mkoenig/python/metabolism/sbml/model_history.py 



List of toy models
Seems we now have three toy models available right now/being worked on
Matthias model (dFBA)
Leandro's model
Ilya's model



Goal for next time
Frank: Get SED-ML script done
add SBO term to all modules (example in: https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/Metabolism/full_model/Metabolism_matrices_annotated_08_L3V1.xml)
Dagmar: Get SBGN-ML files in Git repository
