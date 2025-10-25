## BlurView
### Used in XML layout
```xml
<com.qmdeve.blurview.widget.BlurView
        android:id="@+id/blurView"
        android:layout_width="match_parent"
        android:layout_height="100dp"
        app:blurRadius="20dp"
        app:overlayColor="#66FFFFFF"
        app:cornerRadius="24dp"/>
```

### Property Description

| Attribute Name    | Type | Default value | Description |
|--------------------|------|--------|------|
| `app:blurRadius`   | `dimension` | `10` | Set blur radius |
| `app:overlayColor` | `color` | `#AAFFFFFF` | Set overlay color |
| `app:cornerRadius` | `dimension` | `0` | Set corner radius |

### Use code to set properties
```java
QmBlurView blurView = findViewById(R.id.blurView);
blurView.setBlurRadius(20f);
blurView.setOverlayColor(0x66FFFFFF);
blurView.setCornerRadius(20);
```