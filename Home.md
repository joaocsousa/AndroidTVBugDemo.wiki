If the `RecyclerView` item has height `wrap_content`, such as:

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.leanback.widget.VerticalGridView xmlns:android="http://schemas.android.com/apk/res/android"
    style="?attr/rowsVerticalGridStyle"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

It will render like the following image

![](https://user-images.githubusercontent.com/1117022/77356259-dd36a500-6d3d-11ea-8c01-a0bbcc18ec14.png)

-------------------

If the `RecyclerView` item has fixed height `200dp`, such as:

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.leanback.widget.VerticalGridView xmlns:android="http://schemas.android.com/apk/res/android"
    style="?attr/rowsVerticalGridStyle"
    android:layout_width="match_parent"
    android:layout_height="200dp" />
```

It will render like the following image

![](https://user-images.githubusercontent.com/1117022/77356260-ddcf3b80-6d3d-11ea-874a-e09378406b13.png)