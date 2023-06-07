***Below is too brief and might even be out of date***

Current correct installation, SUPER brief:
```
cd ~
mkdir TagTracker
cd TagTracker
git clone https://github.com/ironwoodcall/TagTracker . 
cp tt_conf_template.py tt_conf.py
edit (vi or pico or whatever works for you)  tt_conf.py
chmod +x update startup
python3 TagTracker.py # to create the tags.txt file
edit (with whatever) tags.txt
```
add `~/TagTracker` to your PATH


