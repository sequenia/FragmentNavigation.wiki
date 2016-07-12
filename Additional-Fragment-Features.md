## Дополнительные возможности Фрагментов
### Задание правила для отображения кнопки назад
```
fragmentSettings
    .setBackButtonVisibilityRule(new BackButtonVisibilityRule() {
        @Override
        public boolean hasBackButton() {
            return needsShowBackButton();
        }
    });
```

В методе **needsShowBackButton()** определяется, показывать кнопку назад или нет.

Чтобы изменения вступили в силу, вызовите метод **updateBackButton(NavigationFragment fragment)** у **NavigationActivity** и передайте в него текущий Фрагмент.

### Задание правила для заголовка
```
fragmentSettings
    .setTitleRule(new TitleRule() {
        @Override
        public String getTitle() {
            return getMyTitle();
        }
    });
```

Метод **getMyTitle()** должен вернуть заголовок в зависимости от каких-либо параметров.

Чтобы изменения вступили в силу, вызовите метод **updateTitle(NavigationFragment fragment)** у **NavigationActivity** и передайте в него текущий Фрагмент.

### Задание дополнительных кнопок меню в тулбаре
```
fragmentSettings.setMenuId(R.menu.fragment_menu);
```

### Задание дополнительно разметки тулбара
```
fragmentSettings..setCustomToolbarLayoutId(R.layout.fragment_dashboard_toolbar_layout);
```