Welcome to the Dialog wiki!
# Android style
* activity window fullscreen
```
 <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        <item name="android:windowFullscreen">true</item>
        <item name="windowNoTitle">true</item>
    </style>
```
windowNoTitle 属性去除action bar。remind: 是windowNoTitle属性，而非android：windowNoTitle属性。
android:windowFullscreen 属性仅控制status bar的显示、隐藏。

* custom dialog fullscreen style
```
<!--remind:
              1.  android:windowIsFloating = false
                     会导致在运行Android18 - Android25 的某些机型上，虽然设置了android:windowFullscreen = true ，
                     但是依然会导致 status bar 未隐藏。-->
    <style name="Theme.AppCompat.Dialog.CustomDialog">
        <!--<item name="android:windowBackground">@null</item>-->
        <!--<item name="android:windowIsFloating">false</item>-->
        <!--<item name="android:backgroundDimEnabled">false</item>-->
        <item name="android:windowFullscreen">true</item>
        <!--<item name="android:windowNoTitle">true</item>-->
        <!--<item name="windowNoTitle">true</item>-->
        <!--<item name="android:windowContentOverlay">@null</item>-->
        <!--<item name="android:windowIsTranslucent">true</item>-->
    </style>
```
remind: 
1. 仅设置 android:windowFullscreen= true。再配合代码指定dialog window的width和height,就能实现dialog fullscreen.
```
 @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.customdialog_sample);

        WindowManager.LayoutParams attributes =
                getWindow().getAttributes();
        attributes.width = getContext().getResources().getDisplayMetrics().widthPixels;
        attributes.height = getContext().getResources().getDisplayMetrics().heightPixels;
        getWindow().setAttributes(attributes);
    }
```
remind: setContentView(R.layout.customdialog_sample),

布局customdialog_sample根布局必须为width = match_parent,height = match_parent.

layout/dialog_example.xml
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center_horizontal|center_vertical"
    android:orientation="vertical">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:adjustViewBounds="true"
        android:background="#33000000"
        android:src="@drawable/me2" />
</LinearLayout>
```
* dialog 其他的 style
```
<item name="android:windowBackground">@null</item>

当宽度距离window边界始终存在一段距离时，设置这个属性。
```

```
 <item name="android:backgroundDimAmount">0.3</item>

修改dialog dim area 的灰度。

```
```
 <item name="android:windowAnimationStyle">@style/dialog_animation</item>

为dialog内部view设置进入、退出动画。

定义进入、退出动画

<style name="dialog_animation" parent="android:Animation">
        <item name="@android:windowEnterAnimation">@anim/push_bottom_in</item>
        <item name="@android:windowExitAnimation">@anim/push_bottom_out</item>
</style>

```

* AppCompatDialog
```
 supportRequestWindowFeature(Window.FEATURE_NO_TITLE);//去标题栏
```
* Dialog
```
requestWindowFeature(Window.FEATURE_NO_TITLE);
```



