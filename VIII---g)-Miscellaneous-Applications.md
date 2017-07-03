# 1. 3Dloader.tar.gz
***
Description of Code File:
1.Open binary/ASCII STL, Wavefront OBJ, ASCII OFF, binary/ASCII PLY, XAML format files'''
2.Please donot use 'uint', 'uint8' and 'uint16' formats in the point cloud files'''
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
# 2.Coordinates to PLY
Explanation of Code Build to Generate a .ply file from X ,Y and Z coordinate of a Point
***
     import numpy as np
     f=open("coord.ply","w+")
the w+ flag is used :+1:  Open for reading and writing.  The file is created if it does not exist, otherwise it is truncated.  The stream is positioned at the beginning of the file.
     s=[]
Initialize an empty list, and we are going to create 8 lines in a .ply general file , so make it's 8 elements as 0
***
     for i in range(9):
     s.append("0")
     #We have assumed X,Y,Z data from ourselves to show a creation
     X=[1,2,3,4]
     Y=[5,3,9,6]
     Z=[8,6,9,4]
     s[0]="ply"
     s[1]="format ascii 1.0"
     s[2]="element vertex "+ str(len(X))
     s[3]="property float32 x"
     s[4]="property float32 y"
     s[5]="property float32 z"
     s[6]="element face 0"
     s[7]="property list uint8 int32 vertex_indices"
     s[8]="end_header"
***
    #Writing the format of a .ply file into "coord.ply" file 
    for i in range(len(s)):
    f.write(s[i]+"\n")
***
    #Adding to .ply file from the coordinates in the list X,Y,Z respectively	
    for i in range(len(X)):
    f.write(str(X[i])+" ")
    f.write(str(Y[i])+" ")
    f.write(str(Z[i])+"\n")

Src :+1: https://en.wikipedia.org/wiki/PLY_(file_format) 
A Save.ply file is made in main directory with the link [SavePLY.py](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/master/SavePLY.py)
in which a function is created to write X,Y,Z coordinate to the final .ply file


# 3.PLYwithFaces.py
The link location is : [PLYwithfaces](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/e470510a2bc3eedaebbbbbdd4840e05c840e7b1e/Miscellanous%20Applications/PLYwithFaces.py).
We have used **Delaunay triangulation**-The Delaunay triangulation is a subdivision of a set of points into a non-overlapping set of triangles, such that no point is inside the circumcircle of any triangle. In practice, such triangulations tend to avoid triangles with small angles.Delaunay triangulation can be computed using scipy.spatial.
***
[Difference between Matlab delaunayn and Scipy Delaunay](https://stackoverflow.com/questions/36604172/difference-between-matlab-delaunayn-and-scipy-delaunay)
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
https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.spatial.Delaunay.html, the general syntax is  
`class scipy.spatial.Delaunay(points, furthest_site=False, incremental=False, qhull_options=None)` so we imported Delaunay from scipy.spatial. The `points : ndarray of floats, shape (npoints, ndim)` , 

    Coordinates of points to triangulate


    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')
Figure is drawn and axis are defined
    path=raw_input("Enter the path of the file\n") #path for opening the file is asked to the user
Open the ply file that has vertices and element face 0
***
    X=[]
    Y=[]
    Z=[]
    StartIndex=0
***
3 empty list and StartIndex is initialized with value 0

    f=open(path,'r')
    lines=f.readlines()
    f.close()
Open the files ,read them and then close,coordinates of the point cloud vertices are extracted from the file
   ***
    for i in lines:
	temp=i.split(' ')
	if (temp[0]=='element'):
		if (temp[1]=='vertex'):
			vertices=long(int(temp[2]))
		if (temp[1]=='face'):
			face=long(int(temp[2]))
***
Now go through each line if it starts with element then it can be element vertices some_value or element face some_value,so split the value with white spaces and then store them as a list in temp,now if temp list elements has a string name 'element' then we check whether next element in temp list is vertices or face, if vertices then store the no. of vertices in vertices using vertices=long(int(temp[2])) else if it is face then store the no. of faces in face using face=long(int(temp[2]))
***
    print "The given file has %d number of vertices and %d number of faces" %(vertices,face)
    coordinates=[]
***
Make a empty list named as coordinates
***
    for i in range(len(lines)):
	temp=lines[i]
***
Store each line again in temp buffer and search for the line end header that denotes end of the ply file header and after it the value of vertex and face begins.
***
    if (temp=='end_header\n'):
***
As soon as we find it , store that line no. index in StartIndex and break
***   
    StartIndex=i+1
    break
***
Now the total no. of vertices will be from line having index - StartIndex to StartIndex+vertices ( the total value of vertices is stored in the variable vertices)
***
    for i in range(StartIndex,(StartIndex+vertices)):
    coordinates.append(lines[i])
***
Now coordinate was initialized now we append each line in the range in the coordinate list.The coordinates are appended in the list X, Y, Z .Now coordinate will contain X Y Z value split it and store it in X[] Y[] and Z[].
***
    for i in coordinates:
	point=i.split(' ')
	X.append(float(point[0]))
	Y.append(float(point[1]))
	Z.append(float(point[2]))

#a scatter plot is created
    surf = ax.scatter(X, Y, Z, zdir='y') 

#a window is created showing the scatter plot
    plt.show()

***
Now create a file named coord.ply using flag w+ and append all data now
***
    f=open("coord.ply","w+")
    s=[]
    for i in range(9):
	s.append("0")
'''X=[1,2,3,4]
Y=[5,3,9,6]
Z=[8,6,9,4]
'''
***
Make numpy array for X Y and Z co-ordinates
***
    u=np.array(X)
    v=np.array(Y)
    z=np.array(Z)
***
A useful link - https://stackoverflow.com/questions/39741163/delaunay-triangulation-of-point-cloud
***
`use of np.array.T` Same as self.transpose(), except that self is returned if self.ndim < 2.
https://docs.scipy.org/doc/scipy/reference/tutorial/spatial.html
***
    tri = Delaunay(np.array([u,v]).T)
the type of tri is <class 'scipy.spatial.qhull.Delaunay'>
***
    num=len(tri.simplices)
the type of tri.simplices is <type 'numpy.ndarray'>  
***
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
***
Till here we have append all data including the vertices in the ply file .Now we add the face data in the file
***
tri.simplices is a numpy array and returns numpy array containing coordinate of faces,so now we traverse each face coordinate using vert and then add 3 in front of it and then write the coordinate forming a triangular face
***
    for vert in tri.simplices:
        f.write("3 "+str(vert[0])+" ")
        f.write(str(vert[1])+" ")
        f.write(str(vert[2])+"\n")
     fig = plt.figure()
     ax = fig.gca(projection='3d')

     ax.plot_trisurf(X, Y, Z, linewidth=0.2, antialiased=True)

     plt.show()
***
Then we use [trisurf](https://plot.ly/python/trisurf/) to plot it.
# 4.REDExtraction.tar.gz

    import cv2
    import numpy as np

    cap = cv2.VideoCapture(0)
    """
    Below code for matplotlib
    import cv2
    import numpy as np
    from matplotlib import pyplot as plt
    img = cv2.imread('dave.jpg',0)
    laplacian = cv2.Laplacian(img,cv2.CV_64F)
    sobelx = cv2.Sobel(img,cv2.CV_64F,1,0,ksize=5)
    sobely = cv2.Sobel(img,cv2.CV_64F,0,1,ksize=5)
    plt.subplot(2,2,1),plt.imshow(img,cmap = 'gray')
    plt.title('Original'), plt.xticks([]), plt.yticks([])
    plt.subplot(2,2,2),plt.imshow(laplacian,cmap = 'gray')
    plt.title('Laplacian'), plt.xticks([]), plt.yticks([])
    plt.subplot(2,2,3),plt.imshow(sobelx,cmap = 'gray')
    plt.title('Sobel X'), plt.xticks([]), plt.yticks([])
    plt.subplot(2,2,4),plt.imshow(sobely,cmap = 'gray')
    plt.title('Sobel Y'), plt.xticks([]), plt.yticks([])
    plt.show()"""
    while(1):

    # Take each frame
    _, frame = cap.read()
    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

    laplacian = cv2.Laplacian(frame,cv2.CV_64F)
    sobelx = cv2.Sobel(frame,cv2.CV_64F,1,0,ksize=5)
    sobely = cv2.Sobel(frame,cv2.CV_64F,0,1,ksize=5)

    cv2.imshow('laplacian',laplacian)
    cv2.imshow('sobelx',sobelx)
    cv2.imshow('sobely',sobely)

    k = cv2.waitKey(5) & 0xFF
    if k == 27:
        break

    cv2.destroyAllWindows()
    cap.release()
***
# 5.Read_Plot_Single_Frame.py
'''This code is a part of the 3D Scanner project'''
'''Developed by team SAAS'''
'''Ekalavya 2017'''
'''IIT Bombay'''
'''This code is used to plot generate scatter plots from the txt files that the software makes'''
'''The code is written to capture a frame from camera input and then parse it and then find it's respective X,Y and Z co-ordinate points and plot it using matplotlib.pyplot as plt'''
    #import the necessary modules
    import matplotlib.pyplot as plt
    from mpl_toolkits.mplot3d import Axes3D
    from matplotlib.ticker import LinearLocator

    fig=plt.figure()
    ax=fig.add_subplot(111,projection='3d')
    path=raw_input("enter path")
    f=open(path,'r')
    data=f.read()
    f.close()

#extract the coordinates from the txt file
    coordinates=data.split('\n\n')
    coordinates[0]=coordinates[0][1:(len(coordinates[0])-1)]
    coordinates[1]=coordinates[1][1:(len(coordinates[1])-1)]

    X=coordinates[0].split(',')
    Y=coordinates[1].split(',')
    Z=[]

    for i in range(len(X)):
	X[i]=long(int(X[i]))
	Y[i]=long(int(Y[i]))
	Z.append(0)
	
#make a scatter plot
    surf=ax.scatter(X,Y,Z)
    plt.show()
# 6.edge_and_contour.tar.gz
    import numpy as np
    import cv2
    im = cv2.imread('rectangle_canny.png')
    imgray = cv2.cvtColor(im,cv2.COLOR_BGR2GRAY)
    ret,thresh = cv2.threshold(imgray,127,255,0)
    image, contours, hierarchy = cv2.findContours(thresh,cv2.RETR_TREE,cv2.CHAIN_APPROX_SIMPLE)
#We want to know no. of boundary points stored.Since contour is a pyhton list containing boundary points as its element.
***
   print contours
   cnt = contours[0]
   pni=cv2.drawContours(img, [cnt], 0, (0,255,0), 3)
   cv2.imshow("pni",pni)
   cv2.waitKey(0)
   cv2.destroyAllWindows()

