# Our first Wodel program

The goal of this tutorial is to implement a small Wodel program and illustrate how to create mutation operators using the Wodel syntax. With that purpose, we will be using this simple [Security Policies ecore meta-model](http://gomezabajo.github.io/Wodel/ecore/SecurityPolicy.ecore).

This is the look of what the Wodel project creator wizard creates:

![Wodel project creator wizard result](http://gomezabajo.github.io/Wodel/images/mutop_tut_01.png)

# First interaction with the Wodel editor code completion assistant

By pressing [ctrl+space] at the left-hand side of the text 'SecurityPolicy', the editor will provide a list with all the classes contained in the Security Policies meta-model that we are using:

![Security Policies classes](http://gomezabajo.github.io/Wodel/images/mutop_tut_02.png)

We can select any of these classes, depending on which of them we would like to use.

# Use of variables

If we include a mutation operator to select or to create an element, and we would like to use that element afterward in the Wodel program, the Wodel DSL provides the functionality to store them in variables. We can use a variable for the object obtained by the mutation operators as follows:

![Wodel variable declaration](http://gomezabajo.github.io/Wodel/images/mutop_tut_03.png)

# Supported mutation primitives

Wodel provides these mutation primitives for object creation/modification/deletion:

* clone: can create a shallow clone for the given object




