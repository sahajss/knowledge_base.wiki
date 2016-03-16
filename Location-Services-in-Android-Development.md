Work in progress...

#Location Services in Android Development

###tldr
**Use Google's _FusedLocationProviderApi_ instead of the built-in Android location listener with GPS/Network provider.**   
If that's all you want from this, thank you for reading this far. If you are interested in the reasons behind my assertion, I invite you to continue below.

###What Does Android Provide?
Android gives you access to the location system service through `getSystemService(Context.LOCATION_SERVICE)`. From this service, you have a few options for retrieving location data. The `requestLocationUpdates()` function has multiple sets of arguments it can take, but the two consistent values are `minDist` and `minTime`.
you can set up a `LocationListener` and use `requestLocationUpdates()` to receive updates on location and provider changes.  


The `LocationListener` gives you four callback functions: `onLocationChanged()`, `onStatusChanged()`, `onProviderEnabled()`, and `onProviderDisabled()`.