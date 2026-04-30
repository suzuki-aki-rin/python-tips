# Tkinter tips

## Do not undo text from initial file load
An example: cannot undo text from inital file load but
            can undo text from non-initial file load
```python
### if needed, separates initial from non-initial load
### In most case, all loads should have edit_reset() and edit_modified(False).

def load_file(self, filepath, initial=False):
    with open(filepath, "r") as f:
        content = f.read()
    self.text.delete("1.0", "end")
    self.text.insert("1.0", content)
    if initial:
        self.text.edit_reset()               # reset all undo history
        self.text.edit_modified(False)       # treat as unmodified baseline
```

## Get values via StringVar/IntVar to watch data I care about

- Not watching the entire widget.
- StringVar is something like a symbolic link.

```python
## self.name_var links to the textvariable of this tk.Entry.
self.name_var  = tk.StringVar()
tk.Entry(self, textvariable=self.name_var).pack()

```

Bad and Good Examples:

```python
########### Bad ##################################################
class App(tk.Tk):
    def __init__(self):
        super().__init__()

        # ❌ Must store the widget just to read its value later
        self.entry_name   = tk.Entry(self)
        self.entry_email  = tk.Entry(self)
        self.entry_age    = tk.Entry(self)

        self.entry_name.pack()
        self.entry_email.pack()
        self.entry_age.pack()

        tk.Button(self, text="Submit", command=self.submit).pack()

    def submit(self):
        # ❌ Tightly coupled to widget internals
        name  = self.entry_name.get()
        email = self.entry_email.get()
        age   = self.entry_age.get()

        # ❌ To pre-fill a value, you need verbose widget manipulation
        self.entry_name.delete(0, tk.END)
        self.entry_name.insert(0, "Default Name")

        print(name, email, age)



########### Good ##################################################
class App(tk.Tk):
    def __init__(self):
        super().__init__()

        # ✅ State lives in Vars — no need to keep widget references
        self.name_var  = tk.StringVar()
        self.email_var = tk.StringVar()
        self.age_var   = tk.IntVar()
        self.agree_var = tk.BooleanVar()

        # Widgets are linked via textvariable= / variable=
        tk.Entry(self, textvariable=self.name_var).pack()
        tk.Entry(self, textvariable=self.email_var).pack()
        tk.Spinbox(self, textvariable=self.age_var, from_=0, to=120).pack()
        tk.Checkbutton(self, text="I agree", variable=self.agree_var).pack()

        tk.Button(self, text="Submit", command=self.submit).pack()

        # ✅ Pre-fill values cleanly — just set the Var
        self.name_var.set("Default Name")
        self.age_var.set(25)

    def submit(self):
        # ✅ Read state without touching any widget
        name  = self.name_var.get()
        email = self.email_var.get()
        age   = self.age_var.get()
        agree = self.agree_var.get()

        print(name, email, age, agree)
```

## tk.StringVar().trace_add(). And get value from StringVar object

```python
self.name_var = tk.StringVar()
self.name_var.trace_add("write", self.on_change)

def on_change(self, var, index, mode):
# if arguments are not needed, I can write  def on_change(self, *args ):
    print(self.name_var.get())
    # if I use argument. same print ouput as the above in this case.
    print (self.getvar(var))
    # if without self, I can use other window or widget like root if root exists
    print (root.getvar(var))
```

## Set color to Text widget according to theme. (ttkbootstrap)
Non-ttkboostrap widget like Tk.Text does not need any codes to change their color(if using theme color).
Same as ttkbootstrap. use ttkbootstrap.Style().theme_use(theme_name).

```python
import ttkbootstrap as tb
...

tb.Style().theme_use(theme_name)
```

