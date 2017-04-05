# CheckBox PLUS - DEPRECATED

```xml
    <phelat.CheckBox.Plus
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        android:textSize="19sp"
        app:font="Your font in assets folder"/>
```

also you can use this widget in your java class

```java
phelat.CheckBox.Plus checkBoxPlus = (phelat.CheckBox.Plus) findViewById(R.id.yourCheckBoxPlus);
checkBoxPlus.setFont("Font name in assets folder");
```