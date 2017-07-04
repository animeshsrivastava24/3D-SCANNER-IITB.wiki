Python Tkinter GUI is imported as tk
***
    import Tkinter as tk
    import Main
***
This is a function that opens a pop-up window
***
    def About():
	PopupWindow=tk.Tk()
	PopupWindow.title("About")
	label1 =tk.Label(PopupWindow, text=Main.AboutText) #it will show the text defined in the variable Main.AboutText
	label1.pack()
Thus a pop up will appear containing information, it will call function from Main.py named as AboutText