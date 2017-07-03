Software (GUI interface):
![](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/master/All_Screenshots/edit%20window.png)
![](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/master/All_Screenshots/main%20window.png)

Menus and Submenus:
1. File Menu:
	Menu containing usual File submenus.
    Submenus:
1. Exit:
		Used for Exiting from the Main Window
2. Edit Menu:
	Menu containing Edit Submenus
    Submenus:
1. Settings:
		Shows the details of Microcontrollers (Arduinoes) and Webcams connected to the system and allows user to choose from the available list. OK button is to be pressed after selecting the Arduino and Webcam from the Combo-Box.
3. Help Menu:
	Menu containing Help Submenus
    Submenus:
1. About:
		This submenu creates a new window and shows the details about the Project and the team that created it.

Widgets in the Main Window:

1. Start Capturing:
	This button when clicked, starts capturing the frames. The frames get saved within the same directory inside a directory with a system generated name based on the current date and time.
2. Stop Capturing:
	This button has been added to stop all the processes in case any problem arises.
3. Show Scatter Plot:
	This button when clicked will generate the final Scatter plot of the coordinates so obtained using Matplotlib’s Scatter function.
4. Show Surface Plot:
	This button when clicked, will generate the Surface plot of the coordinates by using Delaunay Triangulation.
4. Set RGB values:
	Set the RGB values by manually entering the values between 0-255 as per requirement and click on the “Set RGB values” button to apply the changes.		
5. Progress bar:
	The progress bar indicates the current progress in accordance with the rotation of the Stepper motor that rotates the turn table. The process can also be stopped/aborted in the middle by pressing the “Stop Capturing” button.
***
Demonstration:
![](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/master/All_Screenshots/Screenshot%20from%202017-06-28%2001_38_13.png)
![](https://github.com/animeshsrivastava24/3D-SCANNER-IITB/blob/master/All_Screenshots/Screenshot%20from%202017-06-28%2001_33_57.png)
