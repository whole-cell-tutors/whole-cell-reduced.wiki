## Information about the model
ProteinTranslocation model represents the translocation of each protein monomer species into and through the cell membrane (See also [model summary](https://drive.google.com/open?id=0B7b8ClM7CZMrNmplQjJJMUJ6eG8)).
##### Species
1. Small molecules: involved in ATP hydrolysis
  * ATP
  * ADP
  * water
  * PI
  * H+
2. Protein monomers: Includes both cytosolic and membrane/extracellular compartmentalizations for each translocated protein
3. Enzymes:
   * Sec translocase pore: MG_055_170_277_464_476_20MER
   * SecA translocase: MG_072_DIMER

##### Reactions
1. Stoichiometry:        ![equation](http://latex.codecogs.com/gif.latex?monomer%5Ec_i%20&plus;%20a_i%20ATP%20&plus;%20a_i%20H_2%20O%20%5Cxrightarrow%5B%5D%7BSecA%7D%20monomer%5E%7Bm/e%7D_i%20&plus;%20a_i%20ADP%20&plus;%20a_i%20PI%20&plus;%20a_i%20H%5E&plus;)
2. Catalysis: SecA translocase (`MG_072_DIMER`), Sec translocase pore (`MG_055_170_277_464_476_20MER`)
3. Kinetics: first order in the monomers and SecA concentrations
![equation](http://latex.codecogs.com/gif.latex?r_%7B%5Cmathrm%7Btranslocation%7D%7D%20%3D%20%5Cfrac%7Bk_%7B%5Cmathrm%7Bcat%7D%7D%20%5Ccdot%20%5B%5Cmathrm%7BSECA%7D%5D%20%5Ccdot%20%5Cmathrm%7B%5BSECY%5D%7D%20%5Ccdot%20%5Cmathrm%7B%5BMONOMER%5D%7D_i%20%5Ccdot%20%5B%5Cmathrm%7BATP%7D%5D%7D%7B%281%20&plus;%20%5Cfrac%7B%5B%5Cmathrm%7BMONOMER%7D%5D_i%7D%7BKm_%7B1%7D%7D%29%20%5Ccdot%20%281%20&plus;%20%5Cfrac%7B%5Cmathrm%7B%5BATP%5D%7D%7D%7BKm_%7B2%7D%7D%29%7D)

## Files and folders
* `*.txt` files are antimony versions of the model
* `*.xml` files are sbml l2v4 versions of the model

[ProteinTranslocation.xml](https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/ProteinTranslocation/ProteinTranslocation.xml) from the root folder [`whole-cell-reduced\ProteinTranslocation`](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/ProteinTranslocation) is the most recent version of the model.

* [`old_versions`](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/ProteinTranslocation/old_versions) folder contains old versions of the model
* [`src`](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/ProteinTranslocation/src) folder contains script for antimony version of the model generating using `.csv` files from the [`src/resources`](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/ProteinTranslocation/src/resources) folder. These files [`species.csv`](https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/ProteinTranslocation/src/resources/species.csv) and [`reactions.csv`](https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/ProteinTranslocation/src/resources/reactions.csv) contains data (separated by `;`) about species and reactions respectively from the Jonathan's [table](https://github.com/whole-cell-tutors/whole-cell-reduced/blob/master/ProteinTranslocation/src/resources/ProteinTranslocation.xls) (also can be found on the [Google Drive](https://drive.google.com/folderview?id=0B7b8ClM7CZMrOTJ1WE05QklyRjA&usp=sharing&tid=0B7b8ClM7CZMrMFA0ek83ZHNINkE))

## Building the model (how script works)
1. Go to [`src`](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/ProteinTranslocation/src) folder
2. Run `javac AntimonyBuilder.java Reaction.java Species.java` to compile script (if one of these files is changed it might be compiled again)
3. Run `java -classpath . AntimonyBuilder [resultFilePath] [modelName] [pathToFileWithAllowableNames]`. Script will write Antimony model named as `modelName` parameter (_optional_) or `ProteinTranslocation` (_by default_) in the file specified by the `resultFilePath` parameter (_optional_). By default antimony file will be saved in the root folder [`whole-cell-reduced\ProteinTranslocation`](https://github.com/whole-cell-tutors/whole-cell-reduced/tree/master/ProteinTranslocation) with name `ProteinTranslocation.txt`. Also there is a possibility to create model with given subset of species presented. To set path to the file with species names subset the 3rd parameter `pathToFileWithAllowableNames` (_optional_) should be set.<br>
**Note:** if you want to use, e.g., `modelName` parameter, `resultFilePath` parameter must be set. To use `pathToFileWithAllowableNames` parameter one must set both `modelName` and `resultFilePath` parameters.
4. Use something to generate SBML file from the created Antimony. I use [BioUML](http://wiki.biouml.org/index.php/BioUML_wiki) to do it.