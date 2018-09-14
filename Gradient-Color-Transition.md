This doc explains how to create Instagram like Gradient color transition in android.   
 
<p align="center">
  <img width="460" height="300" src="https://github.com/PlexMediaInc/Plex-Design/blob/master/login-animation.gif?raw=true">
</p>   
 

1. Create some gradient color drawables inside drawable Folder.     

a) color1.xml  
```
    <?xml version="1.0" encoding="utf-8"?>
    <shape xmlns:android="http://schemas.android.com/apk/res/android">
    <gradient
        android:startColor="#c44e4e"
        android:endColor="#dcb9b9"
        android:angle="0"/>
    </shape>
```

b) color2.xml
```
    <?xml version="1.0" encoding="utf-8"?>
    <shape xmlns:android="http://schemas.android.com/apk/res/android">
        <gradient
            android:startColor="#680b0b"
            android:endColor="#c6b147"
            android:angle="45"/>
    </shape>
```
          
c) color3.xml
``` 
    <?xml version="1.0" encoding="utf-8"?>
    <shape xmlns:android="http://schemas.android.com/apk/res/android">
        <gradient
            android:startColor="#57caa8"
            android:endColor="#44c74b"
            android:angle="90"/>
    </shape>
```

d) color4.xml
```
 <?xml version="1.0" encoding="utf-8"?>
    <shape xmlns:android="http://schemas.android.com/apk/res/android">
        <gradient
            android:startColor="#7141e2"
            android:endColor="#d46cb3"
            android:angle="135"/>
    </shape>
```
    
==============================================   
2. Create animation list using the above created gradient colors, animation_list.xml, inside drawable folder  

```   
 <?xml version="1.0" encoding="utf-8"?>
    <animation-list xmlns:android="http://schemas.android.com/apk/res/android">
        <item
            android:drawable="@drawable/color1"
            android:duration="10000" />
        <item
            android:drawable="@drawable/color2"
            android:duration="10000" />
        <item
            android:drawable="@drawable/color3"
            android:duration="10000" />
        <item
            android:drawable="@drawable/color4"
            android:duration="10000" />
    </animation-list>
```  
