## DialogHelper

## FixedHoloDatePickerDialog
Enforces the Holo Date Picker to all DatePickers customized to use this class.

```
/** 
In some devices, the DatePickerDialog still prefers the style of Material or any other else, with this line of code in initializing your DatePickerDialog, you can strictly enforce the Holo Theme.
1st Parameter = ContextThemeWrapper
2nd Parameter = OnDateSet Listener
3rd Parameter = Year
4th Parameter = Month
5th Parameter = Day
**/
FixedHoloDatePickerDialog(ContextThemeWrapper(con, android.R.style.Theme_Holo_Dialog), listener, year, month, day);
```

## ProgressDialogHelper
Generates a ProgressDialog to show & hide at the same time. String and behavior for cancellation could be customized

```
/** 
Show the ProgressDialog, 
1st Parameter = the Activity / Context
2nd Parameter = String / String Resource. To display the text while loading.
3rd Parameter = boolean. Cancellable via Back Button.
4th Parameter = boolean. Cancellable via Touch Outside.
**/
ProgressDialogHelper.showProgress(this@Activity, R.string.string, false, false)

/** Hide the ProgressDialog**/
ProgressDialogHelper.hideProgress()
```