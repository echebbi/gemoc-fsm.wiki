## Table of Contents

* [1. Define a graphical editor](#1-define-a-graphical-editor)
* [2. Debug with to the graphical editor](#2-debug-with-the-graphical-editor)

### 1. Define a graphical editor

A graphical editor can be defined with Sirius. To this end, go back to the first Eclipse and:

1. Right-click on the `*.melange` file
2. Select `GEMOC Language`
3. Click on `Generate Animatior Project for language`

A new `<melange-project-name>.debug.design` project should be created. Here, it is `ice.master.fsm.design`.

This project contains a file `description/<language-name>.odesign` that can be edited to configure the graphical editor. See [Sirius Guide](https://wiki.eclipse.org/Sirius/Tutorials/StarterTutorial) for further details. A [GEMOC tutorial](http://gemoc.org/gemoc-studio/publish/tutorial_markedgraph/html/ch06.html) also shows how to set up an animation. 

### 8. Debug with the graphical editor

#### Create the representation

Once the editor is ready, we can use it to display the model. To test it:

1. Launch a new GEMOC with `Run > Run Configurations... > Eclipse Application`
2. [Create a new Representation of your model](https://wiki.eclipse.org/Sirius/Tutorials/StarterTutorial#Test_the_diagram).

#### Launch the Model Animator

It is the same as [Executing the model with the Model Animator](#6-executing-the-model-with-the-model-animator) except that the `Animator` field must be filled with the path to the `.aird` representation file. 