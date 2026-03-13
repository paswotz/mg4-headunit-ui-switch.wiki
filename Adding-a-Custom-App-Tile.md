## Overview

The "More" page in the SAIC/MG Launcher displays a grid of app tiles. Each tile has a name and an icon, and triggers a specific app or function when tapped. This guide explains how to add a new custom tile by patching the relevant Smali and resource files inside `Launcher.apk`.

---

## Architecture

The tile system consists of four layers:

| Layer | File | Responsibility |
|---|---|---|
| **Resources** | `res/values/arrays.xml` | Defines which icons and names appear per car model |
| **Resources** | `res/values/strings.xml` | Defines the display name string for the tile |
| **Click routing** | `MoreFragment$3.smali` | Maps string resource IDs to launch actions via sparse-switch |
| **Launch logic** | `LauncherPresenter.smali` | Contains `doLaunchXxx()` methods that start apps by package name |

When a tile is tapped, the adapter passes the **string resource ID** of the tile's name to `MoreFragment$3.onAppClicked()`, which uses a `sparse-switch` to call the correct `doLaunchXxx()` method on the presenter.

---

## Step-by-Step Guide

### Step 1 — Check if a launch method already exists (`LauncherPresenter.smali`)

Before writing anything, search `LauncherPresenter.smali` for the package name you want to launch:

```smali
const-string v0, "com.saicmotor.saicev"
```

If a `doLaunchXxx()` method already calls your package, **you do not need to add one**. In this example, `doLaunchEvBattery()` already existed:

```smali
.method public doLaunchEvBattery()V
    .locals 2
    const-string v0, "com.saicmotor.saicev"
    const/4 v1, -0x1
    invoke-virtual {p0, v0, v1}, Lcom/saicmotor/launcher/presenter/LauncherPresenter;->doLaunch(Ljava/lang/String;I)V
    return-void
.end method
```

If no method exists, add one following this exact pattern, replacing the package name.

---

### Step 2 — Define the tile string (`res/values/strings.xml`)

Add a new string for the tile label:

```xml
<string name="menu_item_saicev">EV</string>
```

---

### Step 3 — Add the tile to the arrays (`res/values/arrays.xml`)

Find the arrays for your car model. For AS33-style UI these are `as33_more_icon` and `as33_more_name`. Add one entry to **each** array at the same position:

```xml
<array name="as33_more_icon">
    <!-- existing entries ... -->
    <item>@drawable/launcher_as33_more_energy_bg</item>   <!-- NEW: choose an existing drawable -->
</array>

<string-array name="as33_more_name">
    <!-- existing entries ... -->
    <item>@string/menu_item_saicev</item>                 <!-- NEW -->
</string-array>
```

> **Note:** Icon and name must be at the same index in their respective arrays.

---

### Step 4 — First compile to get the resource ID

Decompile and recompile the APK with apktool:

```bash
apktool d Launcher.apk -o Launcher_out
# make your changes
apktool b Launcher_out -o Launcher_patched.apk
```

Then look up the generated resource ID for your new string in:

```
Launcher_out/res/values/public.xml
```

Search for your string name:

```xml
<public type="string" name="menu_item_saicev" id="0x7f0e00e1" />
```

> **Important:** The ID prefix for strings in this APK is always `0x7f0e`. If the prefix is different (e.g. `0x7f08` for drawables), you are looking at the wrong entry.

---

### Step 5 — Add the click handler (`MoreFragment$3.smali`)

**A) Add a new handler block** directly before `:goto_0` at the end of `onAppClicked()`:

```smali
    :sswitch_17
    iget-object p1, p0, Lcom/saicmotor/launcher/view/MoreFragment$3;->this$0:Lcom/saicmotor/launcher/view/MoreFragment;
    invoke-static {p1}, Lcom/saicmotor/launcher/view/MoreFragment;->access$100(Lcom/saicmotor/launcher/view/MoreFragment;)Lcom/saicmotor/launcher/presenter/LauncherPresenter;
    move-result-object p1
    invoke-virtual {p1}, Lcom/saicmotor/launcher/presenter/LauncherPresenter;->doLaunchEvBattery()V
    goto :goto_0

    :goto_0
    return-void
```

> **Note:** Make sure the handler block above it has a `goto :goto_0` at the end, otherwise execution will fall through into your new block.

**B) Add the routing entry to the sparse-switch table**, inserting it in **ascending order** by ID:

```smali
    :sswitch_data_0
    .sparse-switch
        ...
        0x7f0e00d7 -> :sswitch_8
        0x7f0e00e1 -> :sswitch_17   # NEW — your ID here
        0x7f0e0229 -> :sswitch_1
        0x7f0e022f -> :sswitch_0
    .end sparse-switch
```

> **Important:** The sparse-switch table **must be sorted in ascending order**. Inserting an ID out of order will cause a crash.