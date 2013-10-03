The plugin edu.ufc.femtost.disc.sysml2modelica is composed of 7 Eclipse plugin projects. In the folder _common_ of the git repository, you will find plugins that are common to Topcased and Papyrus. Indeed, if you use Topcased or Papyrus, you will have to import these plugins in your workspace. 
 
* edu.ufc.femtost.disc.sysml4modelica.codegen (common folder)
* edu.ufc.femtost.disc.sysml4modelica.modelicametamodel (common folder)	
* edu.ufc.femtost.disc.sysml4modelica.problemmetamodel (common folder)
* edu.ufc.femtost.disc.sysml4modelica.X.profile (X = topcased or papyrus ; plugin-X folder) 	
* edu.ufc.femtost.disc.sysml4modelica.X.sysml2modelica (X = topcased or papyrus ; plugin-X folder) 	
* edu.ufc.femtost.disc.sysml4modelica.X.sysml2problem (X = topcased or papyrus ; plugin-X folder) 	
* edu.ufc.femtost.disc.sysml4modelica.X.ui (X = topcased or papyrus ; plugin-X folder)

NB: If you just want to **use** the SysML-Modelica plugin, you only have to get the update site plugin in the folder _plugin-papyrus_ or _plugin-topcased_, depending which modeler you are using. 

The project **edu.ufc.femtost.disc.sysml4modelica.codegen** is the Acceleo plugin project to generate Modelica code from an instance of the Modelica metamodel (Model-to-Text). It contains 4 .mtl files to generate Modelica code and classes to perform the generation. 

The project **edu.ufc.femtost.disc.sysml4modelica.modelicametamodel** contains the ecore Modelica metamodel. The _metamodel_ folder contains the ecore, the ecorediag (graphic view of the ecore) and the genmodel (to generate classes). This project permits to register the Modelica metamodel in the EMF Registry in order to perform transformation. 

_N.B: The metamodel folder contains the OpenModelicaAbstractSyntax metamodel for future enhancements: it is not used yet._

The project **edu.ufc.femtost.disc.sysml4modelica.problemmetamodel** contains the ecore Problem metamodel. The _metamodel_ folder contains the ecore, the ecorediag (graphic view of the ecore) and the genmodel (to generate classes). This project permits to register the Problem metamodel in the EMF Registry in order to perform transformation. This metamodel is usefull to perform a SysML consistency verification according to the constraints defined in the SysML-Modelica specification.

The project **edu.ufc.femtost.disc.sysml4modelica.X.profile** contains an implementation of the profile defined in the SysML-Modelica specification. The _profile_ folder contains the uml file, umldi (graphic view), ecore and genmodel to register Packages in the EMF-Registry. This project also contains a first implementation of the Modelica Standard library using the profile (only for Topcased). This library can be imported into a Topcased's SysML model to benefit of modelica objects already available. 

_N.B 1: The profile for **Topcased** is not totally compliant with the specification: see [issue 1](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/issues/1) and [issue 2](https://github.com/SysMLModelicaIntegration/edu.ufc.femtost.disc.sysml2modelica/issues/2)_

_N.B 2: The Modelica Standard library is not complete: only few modelica objects are modelised in sysml...it is a very very long work :)_

The project **edu.ufc.femtost.disc.sysml4modelica.X.sysml2modelica** is an ATL plugin project. It permits to transform a SysML model (conforms to the SysML metamodel of Topcased/Papyrus) into a Modelica model (conforms to the Modelica metamodel, available in the edu.ufc.femtost.disc.sysml4modelica.modelicametamodel project). This project contains the ATL file and Java classes to perform the transformation. 

The project **edu.ufc.femtost.disc.sysml4modelica.X.sysml2problem** is an ATL plugin project. It permits to transform a SysML model (conforms to the SysML metamodel of Topcased/Papyrus) into a Problem model (conforms to the Problem metamodel, available in the edu.ufc.femtost.disc.sysml4modelica.problemmetamodel project). This project contains the ATL file and Java classes to perform the transformation and to generate problems according to the constraints defined in the SysML-Modelica specification. 

The project **edu.ufc.femtost.disc.sysml4modelica.X.ui** makes contributions to the Eclipse ui. For instance: right click on a .sysml file and a SysML4Modelica menu is available in the popup menu. Then it is possible to generate only a Modelica model (ATL) or to generate Modelica code (ATL + Acceleo). It is also possible to check the SysML model (ATL sysml2problem).