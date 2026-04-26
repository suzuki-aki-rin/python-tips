# virtual env: venv, poetry

## Use system site-packages (venv)

```bash
###  1. create venv with "--system-site-packages venv" 
python3 -m venv --system-site-packages venv

###  2. modify venv/pyvenv.cfg.
# include-system-site-packages = false # → true
sed -i -e 's/false/true/' venv/pyvenv.cfg

### 3. make sybolic link to a library. ex) gi
# get location of gi
python3 -c "import gi; print(gi.__file__)"
# maybe /usr/lib/python3/dist-packages/gi
# make link like this
ln -s /usr/lib/python3/dist-packages/gi ./venv/lib/python3.14/site-packages/gi
# if one line,
ln -s ${$(python3 -c 'import gi; print(gi.__file__)')%/*} $(python3 -c "import site; print(site.getsitepackages()[0])")/gi
```
