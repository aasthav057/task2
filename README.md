import tkinter as tk

root = tk.Tk()
root.title("Calculator")
root.geometry("320x450")
root.resizable(False, False)

expression = tk.StringVar()

entry = tk.Entry(root, textvariable=expression, font=("Arial", 22), justify="right")
entry.grid(row=0, column=0, columnspan=4, padx=10, pady=10, sticky="nsew")

def press(value):
    expression.set(expression.get() + str(value))

def equal():
    try:
        expression.set(str(eval(expression.get())))
    except:
        expression.set("Error")

def clear():
    expression.set("")

def back():
    expression.set(expression.get()[:-1])

buttons = [
    ("C",1,0),("⌫",1,1),("%",1,2),("/",1,3),
    ("7",2,0),("8",2,1),("9",2,2),("*",2,3),
    ("4",3,0),("5",3,1),("6",3,2),("-",3,3),
    ("1",4,0),("2",4,1),("3",4,2),("+",4,3),
    ("0",5,0),(".",5,1),("=",5,2)
]

for i in range(4):
    root.grid_columnconfigure(i, weight=1)

for i in range(6):
    root.grid_rowconfigure(i, weight=1)

for (text,r,c) in buttons:

    if text=="C":
        cmd=clear
    elif text=="⌫":
        cmd=back
    elif text=="=":
        cmd=equal
    else:
        cmd=lambda t=text: press(t)

    if text=="0":
        tk.Button(root,text=text,font=("Arial",16),command=cmd)\
        .grid(row=r,column=c,columnspan=2,sticky="nsew",padx=3,pady=3)

    elif text=="=":
        tk.Button(root,text=text,font=("Arial",16),command=cmd)\
        .grid(row=5,column=3,sticky="nsew",padx=3,pady=3)

    elif text==".":
        tk.Button(root,text=text,font=("Arial",16),command=cmd)\
        .grid(row=5,column=2,sticky="nsew",padx=3,pady=3)

    else:
        tk.Button(root,text=text,font=("Arial",16),command=cmd)\
        .grid(row=r,column=c,sticky="nsew",padx=3,pady=3)

root.mainloop()
