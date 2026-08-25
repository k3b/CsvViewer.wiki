## Modules / Layers 

The App consists of 4 different layers :

* **CsvViewerAndroid** has all the android specific gui code
* **CsvViewerSwing** has all the "Desktop  App" specific gui code for Windows, Apple, Linux (as proove of concept for portable code)
* **CsvModelLib** is android independent code that is used by Android/Swing/JUnittest 
* automatic **JUnitTests**

![[CsvViewerArchitecture.png]]

### CsvViewerAndroid

This module has all android specific code (Activity, String-Resources, Menü, ....) and delegates as much as possible code to android independant CsvModelLib

Currently each CsvViewerAndroid release has 4 different apk versions (aka "flavors") optimized for different Android versions.
* minSdk29 is optimized for Android-10 ('Q') and later: it does not run on Android-9 and earlier.  
* minSdk24 is optimized for Android-7 ('Nougat') and later: it does not run on Android-6 and earlier.  
* minSdk23 is optimized for Android-6 ('Marshmallow') and later: it does not run on Android-5 and earlier.  
* minSdk21 is optimized for Android-5 ('Lollipop') and later; Contains a known vulnerability : it does not run on Android-4.4 and earlier.
  
The only difference between the Android versions are the external libversions that the App is linked to. Old Libs may contain more bugs/Vulnerabilities and/or less Features. But newer lib versions may not be compatible with older android Version. 

The Android5 App will run on a Android10 device but may contain more bugs/vulnerabilities than the Android10 Version.

All lib Version dependencies are encapsulated in gradle/libs.versions.toml

### CsvViewerSwing

This is more a "Proove of Concept" to demonstrate that CsvModelLib can be used to implementiert a desktop App for Windows/Apple/Linux.

Since there are many Desktop Apps that can be used to view/Filter/sort csv files it is likely that CsvViewerSwing will never be Finished.

### automatic JUnitTests (outside of android)

A Collection of small Test programms where much of the development takes place. This is called test-driven-Development. The Main advantage of these Tests ist that they are very fast and can be executed outside Android.

### CsvModelLib

This Modul contains the gui independent code for the Android/Desktop App.
* TableModel (inspired by Java Swing table Model) has all methods to access table data (row, column, cell (value, type, format), header)
* Convert between csv file format and table model
* Analyse cell Format (i.e is this a DATE cell with Format yyyy mm dd)
* Filter (which rows will be visible)
* Sorter (in which order will the rows be displayed)
 