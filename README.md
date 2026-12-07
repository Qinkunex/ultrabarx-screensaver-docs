# Screensaver App Development Guide

To build a screensaver app, you only need to provide a launchable full-screen Activity and a preview image, and exit when you receive STOP. Everything else shown on screen is up to your app.

> Protocol version: 1
>
> Reference implementation: the `screensaver` module in this repository (package `com.ultrabar.screensaver`).

---

## 1. Quick Start

### 1.1 Declare screensaver metadata

Declare the following inside `<application>` in `AndroidManifest.xml`:

```xml
<application
    android:label="StellarRing"
    android:icon="@mipmap/ic_launcher">

    <!-- Declares that this is a screensaver app -->
    <meta-data
        android:name="ULTRABAR_APP_TYPE"
        android:value="screensaver" />

    <!-- Protocol version; currently always 1 -->
    <meta-data
        android:name="com.ultrabar.screensaver.protocol"
        android:value="1" />

    <!-- Screensaver Activity; fully-qualified name or .XxxActivity -->
    <meta-data
        android:name="com.ultrabar.screensaver.activity"
        android:value=".VideoActivity" />

    <!-- Preview image; required -->
    <meta-data
        android:name="com.ultrabar.screensaver.preview"
        android:resource="@drawable/screensaver_preview" />

</application>
```

All of the metadata above is required. If the preview image is missing, or its resource cannot be read, the app will not appear in the screensaver list.

### 1.2 Declare the control Activity

```xml
<activity
    android:name=".VideoActivity"
    android:exported="true"
    android:launchMode="singleTask"
    android:screenOrientation="landscape"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen">

    <intent-filter>
        <action android:name="com.ultrabar.screensaver.action.STOP" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```

### 1.3 Handle STOP

```java
public class VideoActivity extends Activity {

    private static final String ACTION_STOP = "com.ultrabar.screensaver.action.STOP";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // The screensaver may have already exited; if the host sends a late STOP,
        // finish right away and do not show any UI.
        if (isStop(getIntent())) {
            finish();
            return;
        }

        // Show the screensaver normally
        setContentView(R.layout.activity_screensaver);
    }

    @Override
    protected void onNewIntent(Intent intent) {
        super.onNewIntent(intent);
        if (isStop(intent)) {
            finish();
        }
    }

    private boolean isStop(Intent intent) {
        return intent != null && ACTION_STOP.equals(intent.getAction());
    }
}
```

At this point the screensaver can be launched and stopped normally.

---

## 2. Launch and Stop

### Launch

The host launches the Activity declared in your metadata using an **explicit Component**:

```java
Intent intent = new Intent();
intent.setComponent(new ComponentName(pkg, activityClass));
intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
context.startActivity(intent);
```

- There is **no Action and no Extras** at launch.
- Just show your Activity through its normal launch flow; there are no parameters to parse.

### Stop

When the host needs to close the screensaver, it sends the following to the current Activity:

| Item | Value |
|---|---|
| Action | `com.ultrabar.screensaver.action.STOP` |
| Extras | None |

Call `finish()` when your app receives STOP.

Your app does **not** need to:

- handle touch events;
- send an exit broadcast;
- parse launch parameters;
- care about how the host schedules the screensaver.

Users can also exit the screensaver with the Back key; the system default behavior is all that is needed, with no extra code.

---

## 3. Preview Image (Required)

### 3.1 How to declare it

Using `android:resource` is recommended:

```xml
<meta-data
    android:name="com.ultrabar.screensaver.preview"
    android:resource="@drawable/screensaver_preview" />
```

`android:value` with a resource name is also supported:

```xml
<meta-data
    android:name="com.ultrabar.screensaver.preview"
    android:value="screensaver_preview" />
```

Notes:

- The preview image is required. If it is not declared, or the resource cannot be read, the app will not appear in the screensaver list.
- The preview image must be a resource of the screensaver app itself.
- `android:value` accepts only a resource name — not a path or a URL.
- `file://`, `content://`, and network URLs are not supported.

### 3.2 Recommended specifications

| Item | Recommendation |
|---|---|
| Aspect ratio | About 2:1 |
| Size | 480 × 236 px or 960 × 472 px |
| File size | Under 1 MB |
| Format | PNG / WebP / VectorDrawable |
| Content | Static image; keep the subject centered and avoid critical content near the bottom |

---

## 4. Debugging

```bash
# Install the screensaver app
adb install -r app-debug.apk

# Launch the screensaver manually
adb shell am start -n com.ultrabar.screensaver/.ScreensaverActivity

# Send STOP manually
adb shell am start -a com.ultrabar.screensaver.action.STOP \
  -n com.ultrabar.screensaver/.ScreensaverActivity

# Confirm the current foreground window
adb shell dumpsys window | grep mCurrentFocus
```

---

## 5. Integration Checklist

- [ ] Declare `ULTRABAR_APP_TYPE=screensaver`
- [ ] Declare `com.ultrabar.screensaver.protocol=1`
- [ ] Declare `com.ultrabar.screensaver.activity` with the same value as the control Activity
- [ ] Activity has `exported=true` and `singleTask`
- [ ] Handle STOP in `onCreate` / `onNewIntent` and call `finish()`
- [ ] Declare the preview image metadata and make sure the resource is readable
