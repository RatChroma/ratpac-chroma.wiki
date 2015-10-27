This is a guide explaining the process of moving a GDML geometry built to run in RAT into Chroma. We assume the geometry is correctly defined for RAT.

Summary of Steps

* Use G4DAE to take a geometry loaded into Geant4 and pack into a COLLADA file.  [COLLADA](https://www.khronos.org/collada/) is an xml schema designed to allow easy transfer of 3D modeling information between applications
* Modify the COLLADA file a bit (this is a step compensating for a bug which needs to be fixed.)
* Create a ChromaGeometry wrapper class


## Use G4DAE to make a COLLADA file

First, your copy of Geant4 must be built with the G4DAE package. It is a 3rd-party package written by Simon C. Blyth.  (The version on nudot has it.)

Once G4DAE is part of your Geant4 build, the RAT scons script should detect it and build the necessary components to use it. 

To export the geometry, start up RAT and load your geometry. For e.g.

    rat
    (inside the RAT UI) PreInit> /control/execute prestonsbox.mac

Here type:

    Idle> /dae/write [name of output file].dae
    
You should get two files: [output].dae and [output].dae.txt.  The first is the collada file.

It helps to check if the geometry looks OK.  For Mac OS X users, I've been able to navigate collada files output by G4DAE using [GLC Player](http://www.glc-player.net/), which is free to download.