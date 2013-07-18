This page makes a tutorial to explain how to generate Modelica code from a SysML model in Topcased. This tutorial takes, as an example, the TwoTanks system. 

First of all you have to create a Topcased project : _File -> New -> Other_ then open Topcased and choose Topcased Project (see [screenshot](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/blob/master/imagesWiki/newProject.jpg)).

Then click on _Next_ and fill the _Project Name_ field with _TwoTanks_ and click on _Finish_. Your workspace must contains a Topcased project with an empty _Models_ folder. If you are not on the Topcased perspective go to _Windows -> Open Perspective -> Other -> Topcased Modeling_. 

Now you can add a new SysML model: right-click on the _Models_ folder then _New -> SysML Model with TOPCASED_ (see [screenshot](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/blob/master/imagesWiki/newModel.jpg)). Then fill the Model name with TwoTanks and select Block definition diagram as default diagram then click on Finish (see [screenshot](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/blob/master/imagesWiki/newModel2.jpg)).

You must have now a new SysML model with a BDD. If you click on the _Model_ element in the tree viewer you will be able to apply SysML4Modelica profiles: in the _Profiles_ section of the properties view, add _SyML4Modelica_, _SysML4Modelica::Classes_, _SysML4Modelica::Components_ and _SysML4Modelica::Equations and Algorithms_ packages (see [screenshot](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/blob/master/imagesWiki/applyProfiles.jpg)), then save. 

Now we can start to model the two tanks system:
* Create a block and name it _Design_ then apply the stereotype _ModelicaPackage_ on the block (see [screenshot](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/blob/master/imagesWiki/modelicaPackage.jpg)).   
* Double click on the block _Design_ and create a new _Block definition diagram_.
* Create two new blocks named _Interfaces_ and _Components_ and stereotype them with _ModelicaPackage_.
* Now we can make a first check by doing a right-click on the .sysml file _SysML4Modelica -> Check SysML Model_ (see [screenshot](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/blob/master/imagesWiki/popupMenu.jpg)).If everything is ok you must see an _info_ item in the Problems view of Topcased: this means that the sysml2problem "checker" did not find any errors.

To be continued...

