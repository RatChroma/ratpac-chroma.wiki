This is a guide explaining the process of moving a GDML geometry built to run in RAT into Chroma. We assume the geometry is correctly defined for RAT.

Summary of Steps

* Use G4DAE to take a geometry loaded into Geant4 and pack into a COLLADA file.  [COLLADA](https://www.khronos.org/collada/) is an xml schema designed to allow easy transfer of 3D modeling information between applications
* Create a ChromaGeometry wrapper class which defines the photo-sensitive volumes and the optical properties of the materials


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

## Make a Chroma Wrapper Class

For this example, we will call the exported collada file, example.dae.

Move example.dae to a new folder inside of your chroma installation.  Here I've made a directory, example.

Create the following python module, here named example.py

    import os,sys
    from chroma.importgeo import UserVG4DEAGeo, load_hist_data
    from chroma.geometry import Surface
    import numpy as np

    class example( UserVG4DEAGeo ):
       def __init__(self):
         super(uboone,self).__init__( "examplegeo", "example.dae" )
       def surfacesdict(self):
         pass
       def sensitiveLogicalVolumes(self):
         pass
       def sensitivePhysicalVolumes(self):
         pass
       def channeldict(self):
         pass
       def wireplanevolumes(self):
         pass
       def setaswireplane(self,name,solid):
         pass

As the user, you must define these functions in order to get the geometry to behave properly.  

##### A side note:

Ideally, all this should be in the collada file.  The reason it isn't is due to a design flaw in hacking RAT to use a GDML file to define it's geometry. Work can be put into RAT/G4DAE to collada file to store this information as designed.

### Filling in the functions

#### sensitivePhysicalVolumes(self) and sensitiveLogicalVolumes(self)

This function should return a list of strings which the code will use to define those volumes that are sensitive.

For our example, we have defined several disk "PMTs".  There are multiple physical volumes which all use a logical volume with the name "volTube".  Each physical volume is labeled "tube1", "tube2", "tube3" and so forth. Note that in a GDML definition, the name of the physical volume can be defined by using the 'name' attribute.

Therefore, the two functions should be implemented as such:

    def  sensitiveLogicalVolumes(self):
        return ["volTube"]

    def sensitivePhysicalVolumes(self):
        return ["tube"]

Note that the way chroma will search for the volumes is to look for the presence of the string "volTube" and "tube" in the names of the volumes.  Make sure that the string is unique enough to only identify the logical and physical volumes you want.  In our example, one collada file object that matches the logical volume is:

    <node id="volTube0x28a0db0">

One example of a match to the physical volume is

    <node id="tube10x28a1070">


