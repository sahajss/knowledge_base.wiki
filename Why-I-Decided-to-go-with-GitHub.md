Because you cannot add code to Blackboard.

code!!!
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools" android:layout_width="match_parent"
    android:layout_height="match_parent" android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingBottom="@dimen/activity_vertical_margin" tools:context=".MainActivity">


    <TextView
        android:id="@+id/tv1"
        android:text="X"
        android:textSize="50sp"
        android:layout_width="150dp"
        android:layout_height="150dp"
        android:background="#79ea15" />

    <TextView
        android:id="@+id/tv2"
        android:layout_toRightOf="@id/tv1"
        android:text="Y"
        android:textSize="50sp"
        android:layout_width="fill_parent"
        android:layout_height="150dp"
        android:background="#AAAAAA" />

</RelativeLayout>
```