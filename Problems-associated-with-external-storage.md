* Lot of applications need permission.
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
``` 
* Basically anyone with the above permission can access the files from external storage. Describing more like say We build an app and we can access all the images stored in external storage using above permission
* But most of them do only simple things with it. One example of this is you want to access `photos` in `external storage`, but you might not need `pdf`, `doc` etc. 
* They might not have needed to access the whole storage but earlier they could.
* The files are left in external storage sometimes and occupy space.
* Even though the application is un-installed still the files are left as it is in the external storage.



