#### Student Class Id: 13
#### Student Name: Priyanka Gaikwad


# Camera and GoogleMap Application:


* ## Problem Statement:

 1. Modify the MyMapsActivity class to display user’s current location with a marker on the map along with coordinate details (lat,long)

 2. User's current location should be displayed on map alongwith Lat and Long details.

* ## Objective:

    Users location should be displayed alongwith Lat and Long details.

* ## Approach:

  Mentioned approach taken to implement requirements mentioned above.

* ## Requirement 1:
  
By introducing google() and maven into build.gradle, we will be able to retrieve the most recent version of Play Services. Play Services introduces the Google Location and Activity Recognition API, allowing for the ability to find the user's location.

```
allprojects {
    repositories {
        jcenter()
        google()
        maven {
            url "https://maven.google.com"
        }
    }
}

```


* ## Requirement 2:

Navigate to the MapDemoActivity.java file within the project. Using the Current Place Tutorial as a resource, this class will be modified by introducing the code Google provided (Current Places Tutorial Code).

```
public void onLocationChanged(Location location) {
        // GPS may be turned off
        if (location == null) {
            return;
        }

        // Report to the UI that the location was updated
        LatLng userLoc = new LatLng(location.getLatitude(), location.getLongitude());
        mCurrentLocation = location;
        String msg = "Your Location: " +
                Double.toString(location.getLatitude()) + "," +
                Double.toString(location.getLongitude());
        Toast.makeText(this, msg, Toast.LENGTH_SHORT).show();
        map.addMarker(new MarkerOptions().position(userLoc).title("Your Location"))
                .showInfoWindow();
    }

```

On location change userLoc gets Latitude and Longitude details of the users current location and marker is added to display location of the user.

```
private void getLocationPermission() {
    /*
     * Request location permission, so that we can get the location of the
     * device. The result of the permission request is handled by a callback,
     * onRequestPermissionsResult.
     */

        if (ContextCompat.checkSelfPermission(this.getApplicationContext(),
                android.Manifest.permission.ACCESS_FINE_LOCATION)
                == PackageManager.PERMISSION_GRANTED) {
            mLocationPermissionGranted = true;
        } else {
            ActivityCompat.requestPermissions(this,
                    new String[]{android.Manifest.permission.ACCESS_FINE_LOCATION},
                    PERMISSIONS_REQUEST_ACCESS_FINE_LOCATION);
        }
    }

```
 The above code requests permission of the User and the result of permission is handled by another function called
onRequestPermissionsResult.

* ## User Interface Screenshots:

  ### User Display on emulator:

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-5/CameraMapsApplication/Images/UI.PNG)

  
  ### Location Display on emulator:

![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-5/CameraMapsApplication/Images/Location.PNG)

The code is tested on physical device and screen captures are as follows:
![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-5/CameraMapsApplication/Images/UIDevice.jpg)

 ![](https://github.com/priyankag110/C5551_Student13_ICP/blob/master/ICP-5/CameraMapsApplication/Images/LocationDevice.jpg)

* ## Video link:
   
    [Video Link for execution](https://youtu.be/BYiu9Jb8BXw)
   
* ## References:

     [Google Maps API](https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial)

     [Google Maps API Tutorial Code](https://github.com/googlemaps/androidsamples/blob/master/tutorials/CurrentPlaceDetailsOnMap/app/src/main/java/com/example/currentplacedetailsonmap/MapsActivityCurrentPlace.java)