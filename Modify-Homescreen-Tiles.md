## Overview

The homepage consists of 4 visible tiles arranged horizontally. Each tile is defined in `res/layout/fragment_main_as33.xml` and references a separate layout file for its content.

| Position | ID | Layout file | Default content |
|---|---|---|---|
| 1 (left) | `layout_tab_map` / `layout_tab_phone` | `tab_navi_layout_as33` / `tab_phone_layout_as33` | Navigation or Phone |
| 2 | `layout_tab_media` | `tab_media_layout_as33_pager2` | Media / Radio |
| 3 | `layout_tab_ac1` | `tab_ac_layout_as33` | Climate |
| 4 (right) | `layout_tab_aa_cp` | `tab_aa_cp_layout_as33` | CarPlay / Android Auto |

---

## Showing and Hiding Tiles

Each tile has an `android:visibility` attribute that controls whether it is shown:

- `visible` — tile is shown
- `invisible` — tile is hidden but still occupies space
- `gone` — tile is hidden and takes no space

### Example — Show Navigation instead of Phone tile

In `fragment_main_as33.xml`, the navigation and phone tiles share **the same position**. Only one should be visible at a time:

```xml
<!-- Show Navigation, hide Phone -->
<include android:id="@id/layout_tab_map"
    android:visibility="visible" ... />

<include android:id="@id/layout_tab_phone"
    android:visibility="invisible" ... />
```

```xml
<!-- Show Phone, hide Navigation (default) -->
<include android:id="@id/layout_tab_map"
    android:visibility="invisible" ... />

<include android:id="@id/layout_tab_phone"
    android:visibility="visible" ... />
```

---

## Tile Size and Position

Each tile has three relevant attributes in `fragment_main_as33.xml`:

```xml
android:layout_width="@dimen/dp_405"     <!-- tile width -->
android:layout_height="@dimen/dp_565"    <!-- tile height -->
android:layout_marginTop="@dimen/dp_8"   <!-- top offset -->
```

> **Important for EH32 (MG4):** The original AS33 layout uses `marginTop="@dimen/dp_54"` which causes tiles to be cut off at the bottom on the 10.25" / 1920x720px display. Always use `@dimen/dp_8` instead.

### EH32-compatible values

| Attribute | Value |
|---|---|
| `layout_height` | `@dimen/dp_565` |
| `layout_marginTop` | `@dimen/dp_8` |

---

## Tile Content

Each tile's internal content (icons, text, buttons) is defined in its own layout file. These files are located in `res/layout/`:

| Tile | Layout file | Key elements |
|---|---|---|
| Navigation | `tab_navi_layout_as33.xml` | Map background, Go Home button, Go Office button, road/distance text |
| Phone | `tab_phone_layout_as33.xml` | Call history list, Connect button, contact name |
| Media | `tab_media_layout_as33_pager2.xml` | ViewPager (music + radio views) |
| Climate | `tab_ac_layout_as33.xml` | Temperature controls, fan speed, single/dual zone |
| CarPlay/AA | `tab_aa_cp_layout_as33.xml` | CarPlay and Android Auto icons with divider |

Modifying these files changes the visual appearance of the tile but **not** which app it launches.

---

## Tile Click Behavior

Tapping a tile title opens the corresponding app. The click routing goes through `LauncherPresenter` which calls the appropriate `doLaunchXxx()` method:

| Tile | Presenter method | App/Action |
|---|---|---|
| Navigation | `doLaunchMap()` | Navigation app via AdapterService |
| Phone | `doLaunchBtPhone()` | `com.saicmotor.btphone` |
| Media | `doLaunchMedia()` | Media app |
| Climate | `doLaunchHvac()` | Climate control |
| CarPlay/AA | `doLaunchCarplay()` / `doLaunchAndroidAuto()` | CarPlay or Android Auto |

The click routing is **not** defined in the XML layout files — it is handled in the Smali code. To change which app a tile opens, the `LauncherPresenter.smali` needs to be modified.

---

## Complete `fragment_main_as33.xml` Reference (EH32-patched)

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    android:id="@id/fragment_constriant_main"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <!-- Position 1: Navigation (visible) / Phone (invisible) — swap visibility to switch -->
    <include android:id="@id/layout_tab_map"
        android:visibility="visible"
        android:layout_width="@dimen/dp_405"
        android:layout_height="@dimen/dp_565"
        android:layout_marginLeft="@dimen/dp_35"
        android:layout_marginTop="@dimen/dp_8"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        layout="@layout/tab_navi_layout_as33" />

    <include android:id="@id/layout_tab_phone"
        android:visibility="invisible"
        android:layout_width="@dimen/dp_405"
        android:layout_height="@dimen/dp_565"
        android:layout_marginLeft="@dimen/dp_35"
        android:layout_marginTop="@dimen/dp_8"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        layout="@layout/tab_phone_layout_as33" />

    <!-- Position 2: Media -->
    <include android:id="@id/layout_tab_media"
        android:layout_width="@dimen/dp_405"
        android:layout_height="@dimen/dp_565"
        android:layout_marginLeft="@dimen/dp_26"
        android:layout_marginTop="@dimen/dp_8"
        app:layout_constraintLeft_toRightOf="@id/layout_tab_map"
        app:layout_constraintTop_toTopOf="parent"
        layout="@layout/tab_media_layout_as33_pager2" />

    <!-- Position 3: Climate -->
    <include android:id="@id/layout_tab_ac1"
        android:layout_width="@dimen/dp_405"
        android:layout_height="@dimen/dp_565"
        android:layout_marginLeft="@dimen/dp_26"
        android:layout_marginTop="@dimen/dp_8"
        app:layout_constraintLeft_toRightOf="@id/layout_tab_media"
        app:layout_constraintTop_toTopOf="parent"
        layout="@layout/tab_ac_layout_as33" />

    <!-- Position 4: CarPlay / Android Auto -->
    <include android:id="@id/layout_tab_aa_cp"
        android:layout_width="@dimen/dp_405"
        android:layout_height="@dimen/dp_565"
        android:layout_marginLeft="@dimen/dp_26"
        android:layout_marginTop="@dimen/dp_8"
        app:layout_constraintLeft_toRightOf="@id/layout_tab_ac1"
        app:layout_constraintTop_toTopOf="parent"
        layout="@layout/tab_aa_cp_layout_as33" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
