# TextView PLUS

```xml
    <phelat.TextView.Plus
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        android:gravity="center"
        android:textSize="50sp"
        app:font="Your font in assets folder"/>
```

also you can use this widget in your java class

```java
phelat.TextView.Plus textViewPlus = (phelat.TextView.Plus) findViewById(R.id.yourPlusTextView);
textViewPlus.setFont(getApplicationContext(), "Font name in assets folder");
```