## Adding a postprocessing extension

The Wodel IDE provides an easy way for adding your own postprocessing extension. In this tutorial you will learn to create a postprocessing extension.

## Create an empty Eclipse plug-in

First of all, you will need to create an empty Eclipse plug-in project. In the Wodel IDE, Go to File → New → Plug-in project. Select the following options in the new plug-in project wizard.

![New Application Example Plug-In](http://gomezabajo.github.io/Wodel/images/newAppPlugin.png)

![New Application Example Plug-In Contents](http://gomezabajo.github.io/Wodel/images/newAppContents.png)

## Configure the extension

Go to the Extensions tab on the MANIFEST.MF file and add the MutApplication extension point. Press the finish button.

![New Application Example Select Extension Point](http://gomezabajo.github.io/Wodel/images/newAppSelEP.png)

Press yes to add the new plug-in dependencies.

![New Application Example Add Dependencies](http://gomezabajo.github.io/Wodel/images/newAppDeps.png)

Write the name of the class that implements the extension on the Extension Element Details and click on the class*: link.

![New Application Example Details](http://gomezabajo.github.io/Wodel/images/newAppDetails.png)

Press the finish button.

![New Application Example Class](http://gomezabajo.github.io/Wodel/images/newAppClass.png)

## Develop your postprocessing application

Now you are ready to develop the Wodel postprocessing application. Go to the created Java class file and add the unimplemented methods from the Eclipse code completion assistant. This action will create three methods that are explained below:

    boolean doGenerate(String arg0, String arg1, String arg2, String arg3, IProject arg4, IFolder arg5,
	IFolder arg6, IProgressMonitor arg7) {}

The method doGenerate receives four String arguments: arg0 (Wodel source code filename), arg1 (domain meta-model), arg2 (Wodel project name), and arg3 (mutants output path); one IProject argument: arg4 (Wodel project); two IFolder argument: arg5 (source path folder), and arg6 (configuration path folder); and an IProgressMonitor argument: arg7 (progress monitor).

    String getName() {
        return "Comparison Example";
    }

This method getName() returns the name that identifies the postprocessing application.

    public void doRun(IFile arg0) {}

The doRun() method specifies the commands that are going to be applied when executing the Wodel program along with this postprocessing extension.

## Using the postprocessing extension

Run a second instance of Eclipse and create a new Wodel Project. There you can select to use your new postprocessing extension.

# Acknowledgements

This work has been funded by the Spanish Ministry of Science (RTI2018-095255-B-I00, project "MASSIVE") and the R&D programme of Madrid (P2018/TCS-4314, project "[FORTE](https://antares.sip.ucm.es/forte-cm/)").