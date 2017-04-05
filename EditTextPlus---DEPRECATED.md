# EditText PLUS - DEPRECATED

```xml
    <phelat.EditText.Plus
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Hello World!"
        android:gravity="center"
        android:textSize="20sp"
        app:font="Your font in assets folder"/>
```

also you can use this widget in your java class

```java
phelat.EditText.Plus editTextPlus = (phelat.EditText.Plus) findViewById(R.id.yourPlusEditText);
editTextPlus.setFont("Font name in assets folder");
```