## NoScrollTextView
A TextView that prohibits scrolling, whatever condition is. Could be used via Android XML or Java / Kotlin classes accordingly. Behaves similarly to a normal TextView

```
<NoScrollTextView ...  />
```

## TextViewLinkHandler
Link handler when you have ```autoLink``` in Android XML enabled or is parsing a ```LinkMovementMethod```. Captures ```PHONE```, ```WEB_URL```, and ```EMAIL_ADDRESS```. You can customize the behavior once these links are clicked and do another action instead of proceeding to a browser for example.