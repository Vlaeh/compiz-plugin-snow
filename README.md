# compiz-plugin-snow
Compiz snow plugin (modified for Compiz greater than 0.9.14)
Plugin should work with both "Desktop Wall" and "Desktop Cube" plugins.

## Compilation and installation
To build the plugin you need to have installed packages
- compiz-dev
- xsltproc
- libboost-all-dev

A local installation of the plugin can be done using: 
```sh
  mkdir build
  cd build
  cmake ..
  make install
```
Restarting compiz might be required to take configuration changes into account:
```sh
  compiz --replace &
```

## Uninstall
To uninstall local files, run:

```sh
  make -f CMakeFiles/uninstall.dir/build.make uninstall
```

If configuraiton has been installed as part of the system global schema, run:

```sh
  sudo rm -f /usr/share/glib-2.0/schemas/org.compiz.snow.gschema.xml
  sudo glib-compile-schemas --targetdir=/usr/share/glib-2.0/schemas/ /usr/share/glib-2.0/schemas/  
```


## Configuration
Configuration is done using "CompizConfig Settings Manager" (ccsm)

Recent version prevent modifying configured default options if schama has not been installed as part of the system global schema.
To install the configuraiton schema, run
```sh
  sudo cp "$HOME"/.config/compiz-1/gsettings/schemas/org.compiz.snow.gschema.xml /usr/share/glib-2.0/schemas/
  sudo glib-compile-schemas --targetdir=/usr/share/glib-2.0/schemas/ /usr/share/glib-2.0/schemas/
```

Default key bindings are:
- "Ctrl + Alt + Shift + F3" to display/hide snow
- "Ctrl + Alt + Shift + F4" to select the display mode (over windows, over desktop only, over the whole screen) 

![Configuration screenshot](SnowSettings.png)
