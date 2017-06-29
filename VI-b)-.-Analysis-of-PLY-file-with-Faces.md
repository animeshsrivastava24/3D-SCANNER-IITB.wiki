The link location is : [PLYwithfaces](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/e470510a2bc3eedaebbbbbdd4840e05c840e7b1e/Miscellanous%20Applications/PLYwithFaces.py)
***
Import the necessary packages

    import matplotlib.pyplot as plt

matplotlib.pyplot is a collection of command style functions that make matplotlib work like MATLAB. Each pyplot function makes some change to a figure: e.g., creates a figure, creates a plotting area in a figure, plots some lines in a plotting area, decorates the plot with labels, etc. In matplotlib.pyplot various states are preserved across function calls, so that it keeps track of things like the current figure and plotting area, and the plotting functions are directed to the current axes (please note that “axes” here and in most places in the documentation refers to the axes part of a figure and not the strict mathematical term for more than one axis).

    from mpl_toolkits.mplot3d import Axes3D
An Axes3D object is created just like any other axes using the projection=‘3d’ keyword. Create a new matplotlib.figure.Figure and add a new axes to it of type Axes3D:

    from matplotlib.ticker import LinearLocator
This module contains classes to support completely configurable tick locating and formatting. Although the locators know nothing about major or minor ticks, they are used by the Axis class to support major and minor tick locating and formatting. Generic tick locators and formatters are provided, as well as domain specific custom ones.
    import numpy as np
    import matplotlib.tri as mtri
link 👍 https://matplotlib.org/api/tri_api.html Unstructured triangular grid functions.`class matplotlib.tri.Triangulation(x, y, triangles=None, mask=None)`An unstructured triangular grid consisting of npoints points and ntri triangles. The triangles can either be specified by the user or automatically generated using a `Delaunay triangulation`.


    from scipy.spatial import Delaunay
https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.spatial.Delaunay.html

    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')
    path=raw_input("Enter the path of the file\n") #path for opening the file is asked to the user

    X=[]
    Y=[]
    Z=[]
    StartIndex=0

    f=open(path,'r')
    lines=f.readlines()
    f.close()

    #coordinates of the point cloud vertices are extracted from the file
    for i in lines:
	temp=i.split(' ')
	if (temp[0]=='element'):
		if (temp[1]=='vertex'):
			vertices=long(int(temp[2]))
		if (temp[1]=='face'):
			face=long(int(temp[2]))
    print "The given file has %d number of vertices and %d number of faces" %(vertices,face)

    coordinates=[]

    for i in range(len(lines)):
	temp=lines[i]
	if (temp=='end_header\n'):
		StartIndex=i+1
		break

    for i in range(StartIndex,(StartIndex+vertices)):
			coordinates.append(lines[i])

#the coordinates are appended in the list X, Y, Z
    for i in coordinates:
	point=i.split(' ')
	X.append(float(point[0]))
	Y.append(float(point[1]))
	Z.append(float(point[2]))

#a scatter plot is created
    surf = ax.scatter(X, Y, Z, zdir='y') 

#a window is created showing the scatter plot
    #plt.show()


    f=open("coord.ply","w+")
    s=[]
    for i in range(9):
	s.append("0")
'''X=[1,2,3,4]
Y=[5,3,9,6]
Z=[8,6,9,4]
'''

    u=np.array(X)
    v=np.array(Y)
    z=np.array(Z)
    tri = Delaunay(np.array([u,v]).T)
    num=len(tri.simplices)
    s[0]="ply"
    s[1]="format ascii 1.0"
    s[2]="element vertex "+ str(len(X))
    s[3]="property float32 x"
    s[4]="property float32 y"
    s[5]="property float32 z"
    s[6]="element face "+str(num)
    s[7]="property list uint8 int32 vertex_indices"
    s[8]="end_header"
    for i in range(len(s)):
	f.write(s[i]+"\n")
    for i in range(len(X)):
	f.write(str(X[i])+" ")
	f.write(str(Y[i])+" ")
	f.write(str(Z[i])+"\n")

    for vert in tri.simplices:
        f.write("3 "+str(vert[0])+" ")
        f.write(str(vert[1])+" ")
        f.write(str(vert[2])+"\n")
