To use the SysML-Modelica Transformation plugin, you only have to get the update site plugin in the folder _plugin-papyrus_ or _plugin-topcased_, depending which modeler you are using. 

Sources are structured as follow:

The plugin edu.ufc.femtost.disc.sysml2modelica is composed of 7 Eclipse plugin projects. In the folder _common_ of the git repository, you will find 3 plugin projects that are common to Topcased and Papyrus (metamodels and code generation). The remaining 4 plugin projects are specific to Topcased or Papyrus. 
 
* edu.ufc.femtost.disc.sysml4modelica.codegen (common folder)
* edu.ufc.femtost.disc.sysml4modelica.modelicametamodel (common folder)	
* edu.ufc.femtost.disc.sysml4modelica.problemmetamodel (common folder)
* edu.ufc.femtost.disc.sysml4modelica.X.profile (X = topcased or papyrus ; plugin-X folder) 	
* edu.ufc.femtost.disc.sysml4modelica.X.sysml2modelica (X = topcased or papyrus ; plugin-X folder) 	
* edu.ufc.femtost.disc.sysml4modelica.X.sysml2problem (X = topcased or papyrus ; plugin-X folder) 	
* edu.ufc.femtost.disc.sysml4modelica.X.ui (X = topcased or papyrus ; plugin-X folder) 

The project **edu.ufc.femtost.disc.sysml4modelica.codegen** is the Acceleo plugin project to generate Modelica code from an instance of the Modelica metamodel (Model-to-Text). It contains 4 .mtl files to generate Modelica code and classes to perform the generation. 

The project **edu.ufc.femtost.disc.sysml4modelica.modelicametamodel** contains the ecore Modelica metamodel. The _metamodel_ folder holds the ecore, the ecorediag (graphic view of the ecore) and the genmodel (to generate classes). This project permits to register the Modelica metamodel in the EMF Registry in order to perform transformation. 

_N.B: The metamodel folder contains the OpenModelicaAbstractSyntax metamodel. It is not used yet. Maybe for future improvements..._

The project **edu.ufc.femtost.disc.sysml4modelica.problemmetamodel** has the ecore Problem metamodel. The _metamodel_ folder contains the ecore, the ecorediag (graphical view of the ecore) and the genmodel (to generate classes). This project permits to register the Problem metamodel in the EMF Registry in order to perform transformation. This metamodel is usefull to perform a SysML consistency verification according to the constraints defined in the SysML-Modelica specification.

The project **edu.ufc.femtost.disc.sysml4modelica.X.profile** contains an implementation of the profile defined in the SysML-Modelica specification. The _profile_ folder holds the uml file, umldi (graphic view), ecore and genmodel to register Packages in the EMF-Registry. This project also has a first implementation of the Modelica Standard library using the profile. This library can be imported into a SysML model to benefit of modelica objects already available. 

_N.B 1: The profile for **Topcased** is not totally compliant with the specification: see [issue 1](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/issues/1) and [issue 2](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/issues/2)_

_N.B 2: The SysML Modelica Standard library is not complete: only few modelica objects are modelised in sysml...it is a very very long work :)_

The project **edu.ufc.femtost.disc.sysml4modelica.X.sysml2modelica** is an ATL plugin project. It permits to transform a SysML model (conforms to the SysML metamodel of Topcased/Papyrus) into a Modelica model (conforms to the Modelica metamodel, available in the edu.ufc.femtost.disc.sysml4modelica.modelicametamodel project). This project contains the ATL file and Java classes to perform the transformation. 

The project **edu.ufc.femtost.disc.sysml4modelica.X.sysml2problem** is an ATL plugin project. It permits to transform a SysML model (conforms to the SysML metamodel of Topcased/Papyrus) into a Problem model (conforms to the Problem metamodel, available in the edu.ufc.femtost.disc.sysml4modelica.problemmetamodel project). This project contains the ATL file and Java classes to perform the transformation and to generate problems according to the constraints defined in the SysML-Modelica specification. 

The project **edu.ufc.femtost.disc.sysml4modelica.X.ui** makes contributions to the Eclipse ui: SysML4Modelica popup menu. With this menu you can generate a Modelica model (ATL) only or you can generate Modelica code (ATL + Acceleo). You can also check the consistency of the SysML model (ATL sysml2problem).