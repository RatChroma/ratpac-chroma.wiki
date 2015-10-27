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

### channeldict(self)

This method is expected to return a dictionary connecting the name of physical volumes to their channel numbers.  Here we wish to define a channel number, CH, for each 'tubeX' where CH=X-1.  Channel numbers are important because what Chroma returns is the photon hit times for each channel.

One could make a dictionary explicitly and then return it, but in this example, we generate the dictionary algorithmically.

    def channeldict(self):
        channelmap = {}
        for pmtid in xrange(0,8):
            channelmap["tube%d"%(pmtid+1) ] = pmtid
        return channelmap

###  wireplanevolumes(self) and setaswireplane(self,name,solid)

Like the sensitive volume definitions above, these functions are used to define which surfaces are to act as "wireplanes". This means that the probability of transmission depends on the photon's incident angle.  If not transmitted, the photon is absorbed. This is a very crude approximation obviously.  For instance, it assumes axial symmetry.  Our simple example doesn't have any wire planes yet, so I leave an example for MicroBooNE:

    def wireplanevolumes(self):
        """Returns list of volumes with wire planes"""
        return ['volTPCPlane_PV']

    def setaswireplane(self,name,solid):
        """Gives a chroma Solid. User can set any of the traingles surface to a wireplane. Return True if did. Return False is did not."""
        if "volTPCPlane_PV" in name:
            for n,triangle in enumerate(solid.mesh.triangles):
                nxplane = 0
                for ivert in triangle:
                    if solid.mesh.vertices[ivert,0]==-1281.0:
                        nxplane += 1
                if nxplane==3:
                    print [ solid.mesh.vertices[x] for x in triangle ]
                    solid.surface[ n ] = uboone_wireplane
                    solid.unique_surfaces = np.unique( solid.surface )
            return True
        return False


wireplanevolumes(self) returns a list of physical volumes that might contain a wireplane surface.

setaswireplane(self, name, solid) is doing something a little more complicated.  The function provides a chroma solid object and the name of the wireplane surface to tag.  What the loop is doing is looking through each of the triangles in the chroma solid and finding the exact triangle.  This is awful, I know, but a more permanent solution has not been implemented.

### surfacesdict(self):

Chroma expects that this function will return a dictionary whose key is the name of a surface and whose value is a chroma Surface object. *Note: this step is also a hack. In principle, the collada parser should read this information in and make a Surface Object for us.  But the material definitions for RAT is weird.  So to fix this we will have to write a translator.*

If you go into the collada file, you will find an xml node labeled <library_materials>.  For example:

    <material id="scintillator0x28a2360">

Which is the name of the scintillator material defined in our example (with the memory address appended at the end).

In our example, we have the following implementation:

    def surfacesdict(self):
        # Steel/Scintillator
        steel_surface = Surface("steel_surface")
        steel_surface.set('reflect_diffuse', 0.25)
	steel_surface.set('reflect_specular',0.0)
        steel_surface.set('detect',0.0)
        steel_surface.set('absorb',0.75)
        steel_surface.set('reemit',0.0)
        steel_surface.transmissive = 0
        # Black surface
        black_surface = Surface("black_surface")
        black_surface.set('reflect_diffuse',  0.0 )
        black_surface.set('reflect_specular', 0.0 )
        black_surface.set('absorb', 1.0 )
        black_surface.set('detect', 0.0)
        black_surface.set('reemit', 0.0)
        black_surface.transmissive = 0
        boundary_surfaces = { ("steel_surface", "scintillator"):steel_surface,
                              ("air","steel_surface"):black_surface }
        return boundary_surfaces


## What about Materials?

Currently it seems that material definitions are imported into Chroma via the collada file correctly.

## Running it


## HACK ALERT

You might see this.

    Traceback (most recent call last):
       File "run_example.py", line 52, in <module>
          det = prestonbox()
       File "/home/nudot/chroma_uboone/prestonbox/prestonbox.py", line 17, in __init__
          super(prestonbox,self).__init__( "prestonbox", "prestonsBox.dae" )
       File "/home/nudot/chroma_uboone/chroma_env/local/lib/python2.7/site-packages/Chroma-0.5-py2.7-linux x86_64.egg/chroma/importgeo/uservg4daegeo.py", line 26, in __init__
       DAENode.parse( daefile, sens_mats=[] )
       File "/home/nudot/chroma_uboone/chroma_env/local/lib/python2.7/site-packages/Chroma-0.5-py2.7-linux-x86_64.egg/chroma/g4daenode/g4daenode.py", line 285, in parse
       cls.parse_extra_surface( dae )
       File "/home/nudot/chroma_uboone/chroma_env/local/lib/python2.7/site-packages/Chroma-0.5-py2.7-linux-x86_64.egg/chroma/g4daenode/g4daenode.py", line 305, in parse_extra_surface
       assert extra is not None
    AssertionError
