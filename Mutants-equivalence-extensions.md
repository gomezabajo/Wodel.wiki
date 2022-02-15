## Adding a mutants equivalence extension

The Wodel IDE provides an easy way for adding your own mutants equivalence extensions. In this tutorial you will learn to create an equivalence extension.

## Create an empty Eclipse plug-in

First of all, you will need to create an empty Eclipse plug-in project. In the Wodel IDE, Go to File → New → Plug-in project. Select the following options in the new plug-in project wizard.

![New Comparison Example Plug-In](http://gomezabajo.github.io/Wodel/images/newCmpPlugin.png)

![New Comparison Example Plug-In Contents](http://gomezabajo.github.io/Wodel/images/newCmpContents.png)

![New Comparison Example Plug-In Templates](http://gomezabajo.github.io/Wodel/images/newCmpTemplates.png)

## Configure the extension

Go to the Extensions tab on the MANIFEST.MF file and add the MutComparison extension point. Press the finish button.

![New Comparison Example Select Extension Point](http://gomezabajo.github.io/Wodel/images/newCmpSelEP.png)

Press yes to add the new plug-in dependencies.

![New Comparison Example Add Dependencies](http://gomezabajo.github.io/Wodel/images/newCmpDeps.png)

Write the name of the class that implements the extension on the Extension Element Details and click on the class*: link.

![New Comparison Example Details](http://gomezabajo.github.io/Wodel/images/newCmpDetails.png)

Press the finish button.

![New Comparison Example Class](http://gomezabajo.github.io/Wodel/images/newCmpClass.png)

After that you will need to add the required imported package to the MANIFEST.MF file. This imported package name is comparison.run.

![New Comparison Example Import Packages](http://gomezabajo.github.io/Wodel/images/newCmpImports.png)

## Develop your equivalence extension

Now you are ready to develop the equivalence extension. Go to the created Java class file and add the unimplemented methods from the Eclipse code completion assistant. This action will create three methods that are explained below:

    boolean doCompare(String arg0, String arg1, String arg2) {}

The method doCompare receives three String arguments: arg0 is the path to the domain meta-model; arg1 is the path to the first model of the comparison; and arg2 is the path to the second model of the comparison. Include here your equivalence implementation. This method returns true if the models arg1 and arg2 are equivalent, and false if they are not.

    String getName() {
        return "Comparison Example";
    }

This method getName() returns the name that identifies this equivalence extension. It is the name that will appear on the equivalence extensions drop down list on the preferences page.

    String getURI() {
        return "";
    }

The getURI() method is used to identify which meta-model is going to be compatible with this equivalence extension. When creating an equivalence extension specific for a determined meta-model, you must include here the nsURI of the given meta-model. You can return the empty string "" if you are developing a generic equivalence extension.

## Using the equivalence extension

Run a second instance of Eclipse and create a new Wodel Project. Then you can select to use your new equivalence extension by accessing the Wodel general preferences page.

![New Comparison Example Preferences](http://gomezabajo.github.io/Wodel/images/newCmpPreferences.png)

# Acknowledgements

This work has been funded by the Spanish Ministry of Science (RTI2018-095255-B-I00, project "MASSIVE") and the R&D programme of Madrid (P2018/TCS-4314, project "[FORTE](https://antares.sip.ucm.es/forte-cm/)").


