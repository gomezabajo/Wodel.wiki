## Wodel Tutorial

The goal of this tutorial is to present Wodel through a simple example. You can download a zipped version of the project here, or import it in your Eclipse workspace using the File->New->Other->Wodel->New Wodel Project.

## Introduction

In this tutorial you will create a Wodel project, execute some Wodel mutations, and see all the features that Wodel provides to ease the mutation development.

## Audience

This tutorial is designed for mutation developers that are interested on improving the mutation development process.

This tutorial will bring at intermediate level of expertise, where you will be able to use the Wodel IDE to develop a Wodel program, and generate the mutants. From this level, you can take yourself at higher level of expertise, understanding how to use Wodel with different domains.

## Prerequisites

Before proceeding with this tutorial you should have a good understanding of EMF. If you need more information about EMF, please follow the tutorial available [here](https://eclipsesource.com/blogs/tutorials/emf-tutorial/).

A basic understanding of Eclipse IDE is also required because the examples have been compiled using Eclipse IDE.

## Installing Wodel

Wodel is available as an Eclipse plugin. Install it by choosing Help → Install New Software…. You will need to add the following software site:

http://gomezabajo.github.io/Wodel/update-site/

Select and install Wodel.

## Creating a new Wodel Project

Now create a new Wodel project by choosing File → New → Other… from the main menu. The dialog offers a couple of different project types. Select New Wodel Project from the category Wodel and continue via Next.

![New Wodel Project](http://gomezabajo.github.io/Wodel/images/newWodel.png)

Wizard will guide you through the new project creation process. You will need to introduce the domain meta-model, in order to let the Wodel engine load it.

![New Wodel Project Names](http://gomezabajo.github.io/Wodel/images/newWodel1.png)

![New Wodel Project Meta-Model](http://gomezabajo.github.io/Wodel/images/newWodel2.png)

## Creating a Simple Wodel program

To create a Wodel program, you can start by coding the interesting mutations. Wodel IDE provides code completion, and code validation.

![Wodel Development](http://gomezabajo.github.io/Wodel/images/wodelIDE.png)

## Seed models synthesis

You can introduce your own seed models, or you can choose to automatically generate them with the seed model synthesizer provided by Wodel. Generate a battery of seed models by right-clicking over the .mutator file in the project explorer, and selecting Wodel... → Generate seed models.

![Seed Synthesis Wizard](http://gomezabajo.github.io/Wodel/images/seedWizard.png)

The seed models are stored on the model folder.

## Mutants generation

Generate the mutants by right-clicking over the .mutator file in the project explorer, and selecting Wodel... → Execute Mutations.

![Mutants generation](http://gomezabajo.github.io/Wodel/images/mutantsGeneration.png)
