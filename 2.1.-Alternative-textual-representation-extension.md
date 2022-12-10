## Adding an alternative textual representation extension

The Wodel-Edu IDE provides an easy way to add your own model alternative textual representation extensions. In this tutorial you will learn to create one of these alternative textual representation extensions.

## Create an empty Eclipse plug-in

First of all, you will need to create an empty Eclipse plug-in project. In the Wodel-Edu IDE, Go to File → New → Plug-in project. Select the following options in the new plug-in project wizard.

![New Alternative Textual Example Plug-In](http://gomezabajo.github.io/Wodel/images/newTextPluginEdu.png)

![New Alternative Textual Example Plug-In Contents](http://gomezabajo.github.io/Wodel/images/newTextContentsEdu.png)

![New Alternative Textual Example Plug-In Templates](http://gomezabajo.github.io/Wodel/images/newTextTemplatesEdu.png)

## Configure the extension

Go to the Extensions tab on the MANIFEST.MF file and add the wodel.model2text extension point. Press the finish button.

![New Alternative Textual Example Select Extension Point](http://gomezabajo.github.io/Wodel/images/newTextSelEPEdu.png)

Press yes to add the new plug-in dependencies.

![New Alternative Textual Example Add Dependencies](http://gomezabajo.github.io/Wodel/images/newTextDepsEdu.png)

Write the name of the class that implements the extension on the Extension Element Details and click on the class*: link.

![New Alternative Textual Example Details](http://gomezabajo.github.io/Wodel/images/newTextDetailsEdu.png)

Press the finish button.

![New Alternative Textual Example Class](http://gomezabajo.github.io/Wodel/images/newTextClassEdu.png)

You can verify that the required bundle wodel.model2text is added to the MANIFEST.MF file. If it is not, you must add it manually.

![New Alternative Textual Example Import Packages](http://gomezabajo.github.io/Wodel/images/newTextBundlesEdu.png)

## Develop your alternative textual representation extension

Now you are ready to develop the alternative textual representation extension. Go to the created Java class file and add the unimplemented methods from the Eclipse code completion assistant. This action will create four methods that are explained below:

    String getText(String metamodel, String model) {}

The method getText receives two String arguments: metamodel is the path to the domain meta-model; model is the path to the model to be textually represented; Include here your alternative textual representation implementation. This method returns the String corresponding to the textual representation of the model passed as argument.

    String getId() {
        return "example-exp";
    }

This method getId() returns the identifier of this alternative textual representation extension, the expression that is typed in the Wodel-Edu exercises to get the corresponding textual representation of this implemented extension.

    String getName() {
        return "Alternative textual representation example";
    }

This method getName() returns the name that identifies this alternative textual representation extension, thus the implemented extension can be identified and distinguished from any other.

    String getURI() {
        return "http://example/1.0";
    }

The getURI() method is used to identify which meta-model is going to be compatible with this alternative textual representation extension. When creating an alternative textual representation extension specific for a determined meta-model, you must include here the nsURI of the given meta-model. You can return the empty string "" if you are developing a generic alternative textual representation extension.

## Using the alternative textual representation extension

Run a second instance of Eclipse and create a new Wodel-Edu Project. Then you can use your new alternative textual representation extension by typing, inline in the statement of the exercises:

    %text('example-exp') 

or as a parameter of the configuration of the exercises:

    text='example-exp'

# Acknowledgements

This work has been funded by the Spanish Ministry of Science (RTI2018-095255-B-I00, project "MASSIVE") and the R&D programme of Madrid (P2018/TCS-4314, project "[FORTE](https://antares.sip.ucm.es/forte-cm/)").


