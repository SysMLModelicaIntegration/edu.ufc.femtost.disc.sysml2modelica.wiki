The following are the requirements to use the sysml2modelica plugin in Topcased:

The plugin was not tested on a Topcased Standalone. I recommend to use this guideline to use/contribute the plugin

* Download and install Eclipse-MDT Indigo SR-2 version: [here](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/indigosr2)
* Once the installation is done: start Eclipse then _Help -> Install Modeling Components_ : check ATL and Acceleo for installation.
* When it's done goto the [Topcased download page](http://www.topcased.org/index.php?idd_projet_pere=52&Itemid=60) and download this [pdf file](http://gforge.enseeiht.fr/frs/download.php/3953/InstallationGuidev4.8.pdf).  
* Follow instructions on page 3-4 : _Help -> Install New Software_ then go into the _Available Software Site_ page. Select _Import_ and then select the topcasedBookmarks.xml file (you have to download it [here](http://gforge.enseeiht.fr/scm/viewvc.php/*checkout*/releng/org.topcased.releng/topcasedBookmarks.xml?root=topcased-mm)). All the necessary sites are added, just click on _OK_ to close the dialog window. 

**Warning**: Sometimes after bookmarks import, the Indigo update-site is removed. Topcased requires this update-site to perform installation. Please check that the Indigo update-site is still available after import step and add it again if needed: Indigo - http://download.eclipse.org/releases/indigo
* Then select the TOPCASED 5.3 update-site and install it.

If everything is ok, you can now clone the git hub repository or just get the **edu.ufc.femtost.disc.sysml4modelica.topcased.updatesite** project. 

To install the plugin via the update site: _Help -> Install New Software_ then click on _Add...->Local.._ and choose the **edu.ufc.femtost.disc.sysml4modelica.topcased.updatesite** project (which is in the "plugin-topcased" folder). Give a name then _OK_. You can now install the plugin.

