## Дополнительные возможности библиотеки
### Навигационное меню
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

В библиотеке уже реализованы NavigationDrawer со стандартной разметкой и пользовательской. Описание [тут](https://github.com/sequenia/FragmentNavigation/wiki/NavigationDrawer).

### Собственный TextView для заголовка тулбара
```
activitySettings.setToolbarTitleId(R.id.toolbar_title)
```

### Экран статистики (Вместо стартового экрана)
```
activitySettings.setDashboardScreenId(SCREEN_DASHBOARD);
```

### Изменение экрана в зависимости от текущего фрагмента
```
activitySettings.setScreenChangeListener(new ScreenChangeListener() {
    @Override
    public void onScreenChanged(NavigationFragment currentFragment) {
        // Видимость тулбара в зависимости от секции меню
        View appBarLayout = findViewById(R.id.app_bar);
        switch (currentFragment.getScreenId()) {
            case SCREEN_MENU_WITHOUT_TOOLBAR:
                appBarLayout.setVisibility(View.GONE);
                break;
            default:
                appBarLayout.setVisibility(View.VISIBLE);
                break;
        }
        
        // Дополнительные элементы разметки для указанных экранов
        LinearLayout toolbarFooter = (LinearLayout) findViewById(R.id.toolbar_footer);
        switch (currentFragment.getScreenId()) {
            case SCREEN_MENU_2:
                toolbarFooter.removeAllViews();
                toolbarFooter.addView(getLayoutInflater().inflate(R.layout.tabs, toolbarFooter, false));
                break;
            default:
                toolbarFooter.removeAllViews();
                break;
        }
    }
});
```