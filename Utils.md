## CheckNetwork
Network Connection checker, returns a boolean to the user if there is network connection.

```
CheckNetwork.isInternetAvailable(...)
```

## DebugLog
Simple logging tool that can be switched on/off. Helpful for production based environments where we don't want to expose our logs

On your Application level Class
```
// Initialize DebugLog
DebugLog.isProduction = false
```

Anywhere
```
DebugLog.showException(context, class, throwable) // Shows Throwable / Exception with context and class details
DebugLog.showError(context, string) // Shows Log in error form (RED) so we can determine it easily
DebugLog.printStackTrace(exception) // Shows error message of exception
DebugLog.justPrint("message") // Shows a log in error format
```

## EndlessRecyclerOnScrollListener
Endless Scroll Listener for RecyclerView. Useful for paging results.

```
recyclerView?.addOnScrollListener(object : EndlessRecyclerOnScrollListener(mLayoutManager!!) {
    override fun onLoadMore(currentPage: Int) {
        // Do something once paged.
    }
})
```

## FormHelper
A form helper specifically to be used for text fields such as EditText / InputLayout (Still under construction)

## MathUtils
Contains some math logic for most of its functions. 

* ```shortCount``` makes numbers to display 1k instead of 1000 or 1m instead of 1000000 and so on.
* ```compareVersion``` compares 2 SemVer versions (via String) and returns either 1 or 0 to which is higher. For more information about SemVer please refer to [https://semver.org/](https://semver.org/).
* ```getIdFromUrl``` is self explanatory, for example: http://www.google.com/12 will return 12.

## NetworkStateReceiver
BroadcastReceiver for your NetworkState. Detects if network is available or unavailable. Similar to CheckNetwork, but this could prompt the interfaces in real time e.g. once internet connection is suddenly available do this. The two have different scenarios of usage.

```
// Interface References
networkAvailable()
networkUnavailable()
```