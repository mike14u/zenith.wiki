## DialogHelper
A helper class for your customized Dialogs, Popup Dialogs. Just make sure to create a class and an Inflater (LAYOUT_INFLATER_SERVICE) and instantiate the DialogHelper. It also has some pre-made dialogs ```getConfirmDialog``` ready for use and the ```getCustomDialog```

```
mDialogHelper = DialogHelper(context)
```

To dismiss, just call ```dismiss()```

## FixedHoloDatePickerDialog
Enforces the Holo Date Picker to all DatePickers customized to use this class.

```
FixedHoloDatePickerDialog(ContextThemeWrapper(con, android.R.style.Theme_Holo_Dialog), listener, year, month, day)
```

## ProgressDialogHelper
Generates a ProgressDialog to show & hide at the same time. String and behavior for cancellation could be customized

```
ProgressDialogHelper.showProgress(this@Activity, R.string.string, false, false)
ProgressDialogHelper.hideProgress()
```