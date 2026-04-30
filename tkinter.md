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

I must set theme color manually to Text widget because it is not ttk but tk object.

```python

def update_theme(self):
    colors = tb.Style().colors

    # ── widget base colors ─────────────────────────
    self.text.configure(
        background=colors.inputbg,
        foreground=colors.inputfg,
        insertbackground=colors.inputfg,
        selectbackground=colors.selectbg,
        selectforeground=colors.selectfg,
    )

    # ── tag colors must be re-applied too ──────────
    self.text.tag_configure("important", foreground=colors.primary)
    self.text.tag_configure("warning",   foreground=colors.warning)
    self.text.tag_configure("danger",    foreground=colors.danger)
    self.text.tag_configure("success",   foreground=colors.success)
    self.text.tag_configure("muted",     foreground=colors.secondary)

def _on_theme_change(self, *args):
    tb.Style().theme_use(self.theme_var.get())
    self.content.update_theme()     



## should use register() if number of tk widgets increase
class App(tb.Window):
    def __init__(self):
        super().__init__(themename="flatly")
        self.themeable_frames = []              # ← registry
        self._build()

    def register(self, frame):
        self.themeable_frames.append(frame)     # frames register themselves

    def _on_theme_change(self, *args):
        tb.Style().theme_use(self.theme_var.get())
        for frame in self.themeable_frames:
            frame.update_theme()                # ← one loop, all frames updated


class ContentFrame(tb.Frame):
    def __init__(self, parent, app, **kwargs):
        super().__init__(parent, **kwargs)
        self.app = app
        app.register(self)                      # ← self-registers on creation
        self._build()
```
