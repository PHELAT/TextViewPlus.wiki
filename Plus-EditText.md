# Plus EditText

```xml
    <phelat.widget.PlusEditText
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Hello World!"
        app:font="Your font in assets folder"/>
```

also you can use this widget in your java class

```java
PlusEditText plusEditText = (PlusEditText) findViewById(R.id.yourPlusEditText);
plusEditText.setFont("Font name in assets folder");
```