Current in module there are 4 example marks.
- Today (Purple ring)
- Selected day (Black circle)
- Custom 1 (Red dot)
- Custom 2 (Green rectangle)

![marks1](http://i.imgur.com/nuLYc2n.png)

## Edit

1. XML
```
res/layout/mark_cell_view.xml

every view (mark) has own background drawable: 

res/drawable/mark_today.xml
res/drawable/mark_selected.xml
res/drawable/mark_custom1.xml
res/drawable/mark_custom2.xml

remember to set ID
```

2. DayCellView Bind
```
java/.../view/cell/DayCellView.java

bind here views from xml

private View markToday;
private View markSelected;
private View markCustom1;
private View markCustom2;
...
markToday = findViewById(R.id.mark_today_view);
markSelected = findViewById(R.id.mark_selected_view);
markCustom1 = findViewById(R.id.mark_custom1);
markCustom2 = findViewById(R.id.mark_custom2);
```
