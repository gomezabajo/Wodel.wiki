## Wodel-Edu Tutorial

The goal of this tutorial is to present Wodel-Edu through a simple example. You can download a zipped version of the project here, or import it in your Eclipse workspace using the File->New->Other->Wodel->New Wodel Project.

## Introduction

In this tutorial, you will create a Wodel-Edu project, generate a set of exercises, and see all the features that Wodel-Edu provides to ease exercise generation.

## Audience

This tutorial is designed for professors interested in assistant tools for the generation and automated evaluation of exercises.

This tutorial will bring at intermediate level of expertise, where you will be able to use the Wodel-Edu IDE to generate a set of exercises ready to evaluate the students. From this level, you can take yourself at higher level of expertise, understanding how to use Wodel-Edu with different domains.

## Prerequisites

Before proceeding with this tutorial you should have a good understanding of EMF. If you need more information about EMF, please follow the tutorial available [here](https://eclipsesource.com/blogs/tutorials/emf-tutorial/).

A basic understanding of Eclipse IDE is also required because the examples have been compiled using the Eclipse IDE.

## Installing Wodel-Edu

Wodel-Edu is available as an Eclipse plugin. Install it by choosing Help → Install New Software…. You will need to add the following software site:

https://gomezabajo.github.io/Wodel/update-site/

Select and install the Wodel plugin, it contains its post-processing extension Wodel-Edu.

You also need to have installed Java 8 on your local machine: 

https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html

![Java 8](http://gomezabajo.github.io/Wodel/images/java8.png)

To install Graphviz, follow this link:

https://graphviz.org/download/

To allow Wodel-Edu to use Graphviz you need to add its installation path to the system path.

To install Circuit Macros with batik, uncompress this zip file on your local disk:

https://gomezabajo.github.io/Wodel/tools/dpic.zip

Next, add the folder where you have uncompressed the tool to the Wodel-Edu renderer path in the Wodel-Edu preferences page, as we see next in this tutorial.

## Creating a new Wodel-Edu Project

Now create a new Wodel-Edu project by choosing File → New → Other… from the main menu. The dialog offers a couple of different project types. Select New Wodel Project from the category Wodel. Select the Wodel-Edu post-processing extension and continue via Next.

![New Wodel-Edu Project](http://gomezabajo.github.io/Wodel/images/newWodelEdu.png)

The Wizard will guide you through the new Wodel-Edu project creation process. You will need to introduce the domain meta-model, in order to let the Wodel-Edu engine load it.

![New Wodel-Edu Project Names](http://gomezabajo.github.io/Wodel/images/newWodelEdu1.png)

![New Wodel-Edu Project Meta-Model](http://gomezabajo.github.io/Wodel/images/newWodelEdu2.png)

## Creating a simple Wodel-Edu project

A Wodel-Edu project describes the interesting mutation operators, and their intended execution schedule by means of the Wodel DSL, defines the graphical renderization of the models by means of the ModelDraw DSL, and specifies the textual representation of the models and the mutation operators by means of the ModelText and the MutaText DSLs. Finally, the EduTest DSL describes additional features of the exercises to be generated, such as whether the set of exercises allows reattempts or not, or the exercise kind of each assignment among a set of seven. The Wodel-Edu IDE provides code completion, and code validation.

![Wodel-Edu Development](http://gomezabajo.github.io/Wodel/images/wodelEduIDE.png)

## Seed models synthesis

A Wodel-Edu project is executed on a set of seed models. You can create your own seed models (instances of the domain meta-model), or you can choose to automatically generate them with the seed model synthesizer provided by Wodel-Edu. This is useful to assess the mutation operators' validity and generate large sets of exercises. Generate a battery of seed models by right-clicking over the .mutator file in the project explorer, and selecting Wodel... → Generate seed models.

![Seed Synthesis Wizard](http://gomezabajo.github.io/Wodel/images/seedWizardWodelEdu.png)

The seed models are stored in the model folder.

## Mutants generation

Generate the mutants by right-clicking over the .mutator file in the project explorer, and selecting Wodel... → Execute Mutations.

![Mutants generation](http://gomezabajo.github.io/Wodel/images/contextMenuWodelEdu.png)

The exercises are generated automatically using the different specifications when the mutant generation process has ended.

## Wodel-Edu preferences page

There are some configurable Wodel-Edu features. Configure these features by clicking over Window in the menu bar, and selecting Preferences → Wodel-Edu.

Select the Wodel-Edu mode: web, Moodle, Android or iOS. Next, select the ModelDraw mode: Graphviz or Circuit Macros. Finally, select the ModelDraw renderer path where the binary executable files of the graphical renderer are stored in your local machine.

![General preferences](http://gomezabajo.github.io/Wodel/images/wodelEduPreferences.png)

## Alternative textual representations extension

You can use this [tutorial](https://github.com/gomezabajo/Wodel/wiki/Alternative-textual-representation-example) to create your own alternative textual representation extensions.

# Acknowledgements

This work has been funded by the Spanish Ministry of Science (RTI2018-095255-B-I00, project "MASSIVE") and the R&D programme of Madrid (P2018/TCS-4314, project "[FORTE](https://antares.sip.ucm.es/forte-cm/)").