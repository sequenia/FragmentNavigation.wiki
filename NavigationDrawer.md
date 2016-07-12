Чтобы задать навигационное меню у Activity, вызовите метод **activitySettings.setNavigationMenu**.

```
activitySettings
    .setNavigationMenu(new NavigationMenu() {
      @Override
      public void setupSettings(NavigationMenuSettings navigationMenuSettings) {
          navigationMenuSettings
                  // По элементу меню с id R.id.navigation_menu_screen_1 открыть экран SCREEN_MENU_1
                  .bindMenuItem(R.id.navigation_menu_screen_1, SCREEN_MENU_1)
                  .bindMenuItem(R.id.navigation_menu_screen_2, SCREEN_MENU_2)
                  // Можно добавить сколько угодно навигационных меню.
                  // Это может быть NavigationDrawer, BottomNavigation или любая другая реализация.
                  .addLayout(new NavigationMenuLayout() {
                    // Реализация меню
                  });
      }
  });
```

В библиотеке есть 2 реализации NavigationDrawer:

## Меню со стандартной разметкой

### Создание

```
new NavigationDrawerStandardLayout(R.id.drawer_layout, R.id.navigation, R.string.open, R.string.close);
```

### Разметка

```
<?xml version="1.0" encoding="utf-8"?>
<android.support.v4.widget.DrawerLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/drawer_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.sequenia.samples.MainActivity">

    <android.support.design.widget.NavigationView
            android:id="@+id/navigation"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:layout_gravity="start"
            app:menu="@menu/navigation_menu"/>
        
</android.support.v4.widget.DrawerLayout>
```

### Меню

```
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <group
        android:checkableBehavior="single">

        <item
            android:id="@+id/navigation_menu_screen_1"
            android:title="@string/section_1"/>

        <item
            android:id="@+id/navigation_menu_screen_2"
            android:title="@string/section_2"/>

    </group>
</menu>
```

ID элементов меню используются в методе **navigationMenuSettings.bindMenuItem**

## Меню с пользовательской разметкой

### Создание

```
new NavigationDrawerCustomLayout(R.id.drawer_layout, R.id.navigation, R.string.open, R.string.close) {
    @Override
    public void selectMenuItem(View view) {
        // Настройка выделенного элемента меню
        view.setBackgroundColor(ContextCompat.getColor(MainActivity.this, R.color.colorPrimary));
    }

    @Override
    public void deselectMenuItem(View view) {
        // Настройка не выделенного элемента меню
        view.setBackgroundColor(Color.TRANSPARENT);
    }
});
```

### Разметка

```
<?xml version="1.0" encoding="utf-8"?>
<android.support.v4.widget.DrawerLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/drawer_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.sequenia.samples.MainActivity">

    <android.support.design.widget.NavigationView
        android:id="@+id/navigation"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_gravity="start" >

        <LinearLayout
            android:orientation="vertical"
            android:layout_width="match_parent"
            android:layout_height="match_parent">
        
            <TextView
                android:id="@+id/navigation_menu_screen_1"
                android:text="@string/section_1"
                android:layout_width="match_parent"
                android:layout_height="wrap_content" />
        
            <TextView
                android:id="@+id/navigation_menu_screen_2"
                android:text="@string/section_2"
                android:layout_width="match_parent"
                android:layout_height="wrap_content" />
        
        </LinearLayout>

    </android.support.design.widget.NavigationView>

</android.support.v4.widget.DrawerLayout>
```

ID элементов меню в разметке используются в методе **navigationMenuSettings.bindMenuItem**