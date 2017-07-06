We are using pygame to host the OPEN GL window 
***    
    import pygame as pg
    from pygame.locals import *
***
Mathematical Calculations are done using Numpy
***
    import numpy as np
***
OpenCV does image processing functions
***
    import cv2
***
A series of convenience functions to make basic image processing functions such as translation, rotation, resizing, skeletonization, displaying Matplotlib images, sorting contours, detecting edges, and much more easier with OpenCV and both Python 2.7 and Python 3.
***
    import imutils
***
For plotting functions-
***
    import matplotlib.pyplot as plt
***
#local packages
    from About import *
    from ShowBmp import *
    import ValueSelected
    import Integration

#python inbuilt packages
    import Tkinter as tk
    import ttk
    import os
    import time
***
For Serial Communication with Arduino , pyserial module is imported
    import serial
***
If you want your application to make better use of the computational resources of multi-core machines, you are advised to use multiprocessing. However, threading is still an appropriate model if you want to run multiple I/O-bound tasks simultaneously.So for parallel processing we are using it.
***
    import threading
***
Time module
***
    from time import gmtime, strftime
***
A function Show3D is defined, It will integrate the 48 images captured to make a 3D file

    def Show3D(x):
***
x is defined as the Folder path containing all the 48 images and txt files
***
ScannedObject instance is created using Integration class from Integration Module
***
		ScannedObject=Integration.Integration()

Readfile function imports data from all the captured 48 frames text file and append them ,and provide spherical to cartesian conversion and finally creates x , Y and Z co-ordinate 
		ScannedObject.ReadFile('./'+x)
		ScannedObject.Plot3D()
***
     class Root(): #A class called Root is defined
local variables w(width) and h(height) are specified for the frame	
    w,h=800,600 #
	
	def __init__(self,x,y,z,a,n): #constructor of the class
		#values are assigned to the instance variables
VideoDevicenumber(list) is the index of the camera device for integrated cam its 0
		self.VideoDeviceNumber=x
Names (list) it contains names of camera device 
		self.Names=y
Dict(Dicitonary) contains key:value pair in the form Names:VideoDevicenumber 
		self.Dict=z
Board(list) contains Arduino Devices list
		self.Boards=a
BoardNumber(int) is used to select one device out of multiple connected devices contained in list self.Boards
		self.BoardNumber=n
Tkinter Window root is initialized
		self.root = tk.Tk()
FlagValue decides whether the .png and .txt files are  saved or not, during scanning FlagValue is 1
		self.FlagValue=0
FrameCount is a counter variable
		self.FrameCount=0
X and Y empty list are initialized , they contain X and Y co-ordinates of the current frame
		self.X=[]
		self.Y=[]
RGB low and up ranges are defined for extraction of white and red contours from the captured frame
		self.redlow=240
		self.redup=255
		self.greenlow=150
		self.greenup=255
		self.bluelow=150
		self.blueup=255
setDeviceNumber is used to set the Value of self.VideoDeviceNumber, When the user want to change the Camera Device,the user can choose from the Edit Menu ,this function changes the value of the self.VideoDeviceNumber. 
	def setDeviceNumber(self,x): #callback function to set the VideoDeviceNumber 
		self.VideoDeviceNumber=x

Callback function when 'Settings' is selected
	def func(self):
 The Camera is made inactive using cap.release
		self.cap.release()
From Valueselected.py Combobox is called and a object is created, self.Names,self.Dict and self.Boards are passed as arguments
		obj=ValueSelected.ComboBox(self.Names,self.Dict,self.Boards) #a combobox object is created
And thus Combobox is created 
		obj.CreateComboBox()#combobox is created
Refer to Valueselected to find that .d returns VideoDeviceNumber
		self.VideoDeviceNumber = obj.d #VideoDeviceNumber is assigned
		self.BoardNumber = obj.b #Arduino's BoardNumber is assigned
		print "Opening Device Number:", self.VideoDeviceNumber #Prints a message about the selection of the camera by the user
		self.CreateMainWindow() #The mainwindow is created again

A progress bar function is defined that has no arguments	
	def ProgressbarWindow(self):
A tk.DoubleVar is defined		
		self.ProgressVar = tk.DoubleVar() #here you have ints but when calc. %'s usually floats
		self.TheLabel = tk.Label(self.root, text="Percentage completed")
		self.TheLabel.pack()
The maximum limit of progressbar is defined as 48 as no. of frames is 48
		self.progressbar = ttk.Progressbar(self.root, variable=self.ProgressVar, maximum=48)
		self.progressbar.pack()

Capture is the callback function to start the rotation of the stepper motor and save the .png files and coordinates in .txt files, restrat the process	
	def Capture(self): 
		
		self.FlagValue=1 #FlagValue is a flag that is turned 0 to stop the stepper and the saving of images and 1 to start
		self.FrameCount=0 #It is a counter variable used to count the number of frames captured
		self.FolderName=strftime("%Y-%m-%d_%H:%M:%S", gmtime()) #string to store the folder name "<CurrentDate CurrentTime>"
A folder is created using data of date and time of current scan, made in directory
		os.mkdir('./'+self.FolderName) #creates a folder in the local directory
		os.chdir('./'+self.FolderName) 
Changes the directory to the created directory so to avoid nested folder creation
Progessbar is called when scanning starts
		self.ProgressbarWindow()
		
	
	def StopCapture(self):
		self.FlagValue=0 # makes the flag value to 0 to stop the capturing of frames
		self.FrameCount=0
The directory is changes to prevent nested folder formation
		os.chdir('../')
pack_forget removes progressbar after scanning is stopped
		self.progressbar.pack_forget()
		self.TheLabel.pack_forget()
			
	
	def plot(self):
		#some local variables are created
		X=[]
		Y=[]
		temp1=[]
		temp=[]
		towrite=[]
The under written functions are for extracting the coordinates from file Contour numpy.ndarray datatype
self.c is a list of contours extarcted from the image(It's defined below in a fucntion)
Now c contains a no. of numpy array as 
[[x,x,x,x,x][y,y,y,y]]
[[x,x,x,x,x][y,y,y,y]]
.
.
.
So to find x and y , go to first element of each numpy array and put it in temp1
		for i in range(len(self.c)):
			temp1.append(self.c[i][0])
Now traverse temp1 and typecast it to string after splitting and separating it
		for i in range(len(temp1)):
Append the data to temp
			temp.append(str(temp1[i]).split(','))
Now extract the information between [    ] and append to towrite
		for i in temp:
			a=(str(i[0]).split('['))[1].split(']')[0] #Extract the information between two square brackets
			towrite.append(a)
		
A file is opened to write the coordinates of the contour 
		f=open(str(self.FrameCount)+".txt", 'w') 
		for i in towrite:
The no. that are extracted can be for example: if this denotes -> space
100,->99,->->4 spaces can be present in between so we reduced the spaces if present
			i=str(i)
			i=i.strip()
			i=i.replace('   ',' ')
			i=i.replace('  ', ' ')
			i=i.strip()
			temp=i.split(' ')
			self.X.append(int(temp[0]))
			self.Y.append(-int(temp[1]))	
		f.write(str(self.X)+'\n\n')
		f.write(str(self.Y)+'\n\n')
		f.close()
and wrote the data in a file and closed it	
The values that were defined above were called in the function below
	def SetRGBValues(self): #function to set the RGB values in the variables
		self.redlow=int(self.rlow.get())
		self.redup=int(self.rup.get())
		self.greenlow=int(self.glow.get())
		self.greenup=int(self.gup.get())
		self.bluelow=int(self.blow.get())
		self.blueup=int(self.bhigh.get())
From Integration function a function is called
	def PlotPointCloud(self): #callback function to plot the point cloud
		ScannedObject=Integration.Integration()
		ScannedObject.ReadFile('./')
		ScannedObject.CalculateXYZ()
		ScannedObject.PlotScatter()
		self.FlagValue=0 
		self.FrameCount=0
		os.chdir('../')
		
	
	def PlotSurfacePlot(self): #callback function to plot the surface plot
		ScannedObject=Integration.Integration()
		ScannedObject.ReadFile('./')
		ScannedObject.CalculateXYZ()
		ScannedObject.PlotTrisurf()
		self.FlagValue=0
		self.FrameCount=0
		os.chdir('../')
	
			
	def ShowFrame(self):
		try:
				del self.embed
		except:
				pass
		self.cap = cv2.VideoCapture(self.VideoDeviceNumber) #Video Device(webcam) is opened
		self.embed = tk.Frame(self.root, width=Root.w, height=Root.h)#a frame called 'embed' is created that hosts the pygame graphics
		self.embed.pack() #The frame is packed
		self.button=tk.Button(self.root, text="Start Capturing", command=self.Capture) #Button is created 
		self.button.pack() #Button is packed in left side
		self.button=tk.Button(self.root, text="Stop Capturing" , command=self.StopCapture) #Button is created 
		self.button.pack() #Button is packed in right side
		self.button=tk.Button(self.root, text="Plot Point Cloud" , command=self.PlotPointCloud) #Button is created 
		self.button.pack() #Button is packed in right side
		self.button=tk.Button(self.root, text="Plot Surface Plot" , command=self.PlotSurfacePlot) #Button is created 
		self.button.pack() #Button is packed in right side
		
		#variables to set the lower and the upper values of RGB are initialised
		self.rlow=tk.StringVar(self.root)
self.rlow.set is used to set the default value defined before
		self.rlow.set(self.redlow)
		self.entry_rlow=tk.Entry(self.root, textvariable=self.rlow)
		self.entry_rlow.pack()
		self.rup=tk.StringVar(self.root)
		self.rup.set(self.redup)
		self.entry_rup=tk.Entry(self.root, textvariable=self.rup)
		self.entry_rup.pack()
		self.glow=tk.StringVar(self.root)
		self.glow.set(self.greenlow)
		self.entry_glow=tk.Entry(self.root, textvariable=self.glow)
		self.entry_glow.pack()
		self.gup=tk.StringVar(self.root)
		self.gup.set(self.greenup)
		self.entry_gup=tk.Entry(self.root, textvariable=self.gup)
		self.entry_gup.pack()
		self.blow=tk.StringVar(self.root)
		self.blow.set(self.bluelow)
		self.entry_blow=tk.Entry(self.root, textvariable=self.blow)
		self.entry_blow.pack()
		self.bhigh=tk.StringVar(self.root)
		self.bhigh.set(self.blueup)
		self.entry_bhigh=tk.Entry(self.root, textvariable=self.bhigh)
		self.entry_bhigh.pack()
		self.SetButton=tk.Button(self.root, text="Set RGB Values", command=self.SetRGBValues) #Button is created 
		self.SetButton.pack() #Button is packed in left side
The below code tells pygame window to embed in the Tkinter Frame
		os.environ['SDL_WINDOWID'] = str(self.embed.winfo_id())# Tell pygame's SDL window which window ID to use
		self.root.update() #the window is updated
		pg.display.init()# Usual pygame initialization
		pg.display.set_mode((640,480), DOUBLEBUF|OPENGL|HWSURFACE|RESIZABLE) #refer to https://www.pygame.org/docs/ref/display.html
		
		while 1:
			_, self.frame = self.cap.read() #Read the video device input
			#self.frame = cv2.flip(self.frame, 1) #This should be uncommented to get the mirror image of the actual frame
			self.lower = np.array([self.bluelow,self.greenlow,self.redlow]) #lower limit of BGR values of the laser line
			self.upper= np.array([self.blueup,self.greenup,self.redup]) #upper limit of BGR values of the laser line
			self.mask = cv2.inRange(self.frame, self.lower, self.upper) #create a mask within the specified values of RED
			self.output_img = self.frame.copy() #a copy of the main frame is created
			self.output_img[np.where(self.mask==0)] = 0 #where the mask value is 0, make those coordinates black
			self.output_img[np.where(self.mask>100)] =255 #The target points, or the points which belong to the laser line are displayed in white
			self.gray = cv2.cvtColor(self.output_img, cv2.COLOR_BGR2GRAY)
			self.gray = cv2.GaussianBlur(self.gray, (5, 5), 0)
			self.thresh = cv2.threshold(self.gray, 45, 255, cv2.THRESH_BINARY)[1]
			self.thresh = cv2.erode(self.thresh, None, iterations=2)
			self.thresh = cv2.dilate(self.thresh, None, iterations=2)
			
			#finding the contours with RED colour
			self.cnts = cv2.findContours(self.thresh.copy(), cv2.RETR_EXTERNAL,cv2.CHAIN_APPROX_SIMPLE)
			self.cnts = self.cnts[0] if imutils.is_cv2() else self.cnts[1]
			
			for i in range(len(self.cnts)):
				self.c=self.cnts[i]
				cv2.drawContours(self.output_img, [self.c], -1, (0, 255, 255), 2) #Draw all the contours with a red background
				if (self.FlagValue==1):
plot function is used to make txt files of each frame
						self.plot()	
			self.im=ShowBmp(self.output_img) #process the output_img with OpenGL functions defined inside ShowBmp
			wall(self.im) #create the wall to be displayed in pygame
			pg.display.flip()# Update the pygame display
			
			if (self.FlagValue==1 and self.FrameCount<48):
				ser=serial.Serial('/dev/'+self.Boards[self.BoardNumber-1], 9600) #open the serial port
				ser.write(b'1') #write serial data
				cv2.imwrite(str(self.FrameCount)+'.png',self.output_img) #save the .png image
				self.ProgressVar.set(self.FrameCount)
				self.root.update_idletasks()
				time.sleep(0.3) #pause the code for 200ms
Serial available working
				if ser.inWaiting():
					BytesAvailable=ser.inWaiting()
					SerialReadData=ser.read(BytesAvailable)
					if (SerialReadData=='.'):
						self.FrameCount+=1 #increase the frame counter
						#print self.FrameCount
				#self.FrameCount+=1
			if (self.FlagValue==1 and self.FrameCount==48): 
				self.FlagValue=0
				self.FrameCount=0
				self.progressbar.pack_forget()
				self.TheLabel.pack_forget()
				
			self.root.update()# Update the Tk display
	
	def CreateMainWindow(self):
		self.root.wm_title("Webcam Interface") #assign title to the root window
		menubar = tk.Menu(self.root) #Menubar widget is created
		filemenu = tk.Menu(menubar, tearoff=0) #Filemenu is created
		filemenu.add_command(label="Exit", command=self.root.destroy)
		menubar.add_cascade(label="File", menu=filemenu)
		editmenu = tk.Menu(menubar, tearoff=0)
		menubar.add_cascade(label="Edit", menu=editmenu)
		self.VideoDeviceName=tk.StringVar()		
		editmenu.add_radiobutton(label="Settings", command=self.func)
		helpmenu = tk.Menu(menubar, tearoff=0)
		helpmenu.add_command(label="About", command=About)
		menubar.add_cascade(label="Help", menu=helpmenu)
		self.root.config(menu=menubar)#menubar is packed in the frame
		self.ShowFrame()

'''This code is a part of the 3D Scanner project'''
'''Developed by team SAAS'''
'''Ekalavya 2017'''
'''IIT Bombay'''		
