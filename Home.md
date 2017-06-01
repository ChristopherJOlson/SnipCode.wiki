from tkinter import *

class MyFirstGUI:
    def __init__(self, master):
        self.colours = ['red','green','orange','white','yellow','blue']
        self.Color_Order = {}
        self.Order_Color = {}
        r=0
        for c in self.colours:
            self.Color_Order[c]=r
            self.Order_Color[r]=c
            r = r + 1
        
        self.master = master
        master.title("List Ordering")

        self.label = Label(master, text="This is our first GUI!")
        self.label.grid(row=0, column=0)

        self.greet_button = Button(master, text="Add", command=self.test)
        self.greet_button.grid(row=1, column=0)
        
        self.entry = Entry(master)
        self.entry.grid(row=2, column=0)
        self.buildlist()

    def test(self):
        self.Color_Order[self.entry.get()]=len(self.Order_Color)
        self.Order_Color[len(self.Color_Order)-1]=self.entry.get()
        print(self.Color_Order)
        print(self.Order_Color)
        
        self.buildlist()
        
        
    def greet(self,r):
        Temp = self.Order_Color[r-1]
        self.Order_Color[r-1]=self.Order_Color[r]
        self.Order_Color[r]=Temp
        for x in self.Order_Color:
            self.Color_Order[self.Order_Color[x]]=x

        
        
        
        self.buildlist()
        
    def buildlist(self):
        
        n = 3

        for c in self.Color_Order:
            Label(text=c, relief=RIDGE,width=15).grid(row=self.Color_Order[c]+n,column=1)
            Entry(bg=c, relief=SUNKEN,width=10).grid(row=self.Color_Order[c]+n,column=2)
            if self.Color_Order[c]>0:
                Button(text="UP-"+c,width = 20,command=lambda r=self.Color_Order[c]:self.greet(r)).grid(row=self.Color_Order[c]+n,column=0)

root = Tk()
my_gui = MyFirstGUI(root)
root.mainloop()
