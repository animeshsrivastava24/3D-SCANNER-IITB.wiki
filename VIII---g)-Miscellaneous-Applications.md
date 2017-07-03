1. 3Dloader.tar.gz
Description of Code File:
'''Open binary/ASCII STL, Wavefront OBJ, ASCII OFF, binary/ASCII PLY, XAML format files'''
'''Please donot use 'uint', 'uint8' and 'uint16' formats in the point cloud files'''
'''Team SAAS, Ekalavya 2017'''
***
#import the necessary packages
    import numpy as np  
***
    import trimesh
***
Trimesh is a Python (2.7-3*) library for loading and using triangular meshes. The goal of the library is to provide a fully featured Trimesh object which allows for easy manipulation and analysis, in the style of the excellent Polygon object in the Shapely library.
  
    import os

    print "Please give the file path"
    path=raw_input() #path of the file to be opened is given
    newpath=path.replace('.ply','copy.ply')
We have used trimesh library here - Trimesh function can plot the .ply files having face elements define. For `element face 0` it cannot plot it
***
A new path for making the copy of the file is created,the file is opened for reading
    o=open(path,'r')
All the data inside the file is saved in form of a string 
***
    data=o.read()
    o.close() 
***
The file is closed after the data is read.
This following step is done to fix a bug with trimesh. trimesh 2.11 has some issues with the uint8 data type.
Hence the uint8 and uint16 data types are being converted into float32 
***
    try:
	data=data.replace('uint8','float32')
    except:
	pass
    try:
	data=data.replace('uint16','float32')
    except:
	pass
***
Now all the data is read and put in `data` having <datatype= string>
This step writes the data into a temporary buffer file that is used only during the execution of the program
    f=open(newpath,'w')
    f.write(data)
    f.close()
***
Now give the newpath to trimesh.load after correction of the bug in trimesh, 
***
    mesh = trimesh.load_mesh(newpath)# load a mesh file from its path
    mesh.vertices -= mesh.center_mass # to set the volumetric center of mass as the origin of the object
    mesh.show()

    os.remove(newpath) # the temporary file is removed
